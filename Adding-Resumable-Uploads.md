In this walkthrough we will be adding [resumable uploads][tus] to a Roda & Sequel app,
which are suitable when dealing with large files (e.g. videos). We will create a separate
abstract uploader that will handle files uploaded to the [resumable endpoint][tus-ruby-server],
so that if you're uploading other smaller files they can still use the regular workflow.
Uploads will be stored on AWS S3 to make it automatically work on Heroku.

## Installation

Add Shrine, aws-sdk-s3, [tus-ruby-server] and [shrine-tus] to the Gemfile:

```rb
# Gemfile

gem "shrine", "~> 2.9"
gem "aws-sdk-s3", "~> 1.2"
gem "tus-server", "~> 2.0"
gem "shrine-tus", "~> 1.2"
gem "goliath-rack_proxy", "~> 1.0" # if running the tus server standalone
```

## Configuration

Create an initializer that will be loaded when your app boots, where you
configure your storage and load initial plugins.

```rb
# config/shrine.rb

require "shrine"
require "shrine/storage/s3"
require "shrine/storage/tus"

s3_options = {
  access_key_id:     "<YOUR_ACCESS_KEY_ID>",
  secret_access_key: "<YOUR_SECRET_ACCESS_KEY>",
  region:            "<YOUR_REGION>",
  bucket:            "<YOUR_BUCKET>",
}

Shrine.storages = {
  cache: Shrine::Storage::S3.new(prefix: "cache", **s3_options),
  store: Shrine::Storage::S3.new(prefix: "store", **s3_options),
  tus:   Shrine::Storage::Tus.new,
}

Shrine.plugin :sequel # load integration for the Sequel ORM
Shrine.plugin :cached_attachment_data # for forms
```

## Uploader

First create an abstract uploader that will handle files uploaded to
the tus server.

```rb
# uploaders/tus_uploader.rb

class TusUploader < Shrine
  # use Shrine::Storage::Tus for temporary storage
  storages[:cache] = storages[:tus]
end
```

Next create your uploader that subclasses the abstract uploader:

```rb
# uploaders/video_uploader.rb

class VideoUploader < TusUploader
end
```

Now add an attachment attribute to your model:

```rb
# models/movie.rb

class Movie < Sequel::Model
  include VideoUploader::Attachment.new(:video)
end
```

You'll also need to add the `<attachment>_data` text or JSON column to that
table:

```rb
Sequel.migration do
  change do
    add_column :movies, :video_data, :text
  end
end
```

## View

In your model form you can now add form fields for the attachment attribute, and
an image tag for the preview:

```erb
<div class="form-group">
  <input type="hidden" name="movie[video]" value="<%= @movie.cached_video_data %>" class="upload-hidden">
  <input type="file" name="movie[video]" class="upload-file">
</div>
```

The file field will be used for choosing files, and the hidden field for
storing uploaded file data and retaining it across form redisplays in case
of validation errors.

## Direct upload

We can now add asynchronous direct uploads to the mix. We'll be using a
JavaScript file upload library called [Uppy] (which will require [tus-js-client]
as well) to upload files to a tus server.

## Tus server

The tus server handles resumable uploads from a tus client, in our case will be
using [tus-ruby-server]. For optimal performance it's best to run it on [Goliath]
as a standalone process. You can create a `tus.rb` file with a [goliath-rack_proxy]
setup, telling the tus server to store uploaded data on AWS S3, and run it port 9000.

```rb
# tus.rb

require "tus/server"
require "goliath/rack_proxy"

Tus::Server.opts[:storage] = Tus::Storage::S3.new(
  access_key_id:     "<YOUR_ACCESS_KEY_ID>",
  secret_access_key: "<YOUR_SECRET_ACCESS_KEY>",
  region:            "<YOUR_REGION>",
  bucket:            "<YOUR_BUCKET>",
  prefix:            "tus", # separate it from permanent Shrine storage
)

class GoliathTusServer < Goliath::RackProxy
  rack_app Tus::Server
  rewindable_input false # set to true if you're using checksums
end
```
```sh
$ bundle exec ruby tus.rb --stdout # runs on port 9000
```

Alternatively, you can mount the tus server inside your app, in which case
it will run in the same process and on the same web server as your app. See
the "[Usage]" section in the tus-ruby-server README for more details.

You'll want to periodically expire old uploads, see the "[Expiration]" section
in the tus-ruby-server README for more details.

### Uppy

Now we can setup Uppy to asynchronous uploads. The easiest way to install it
is to pull the JavaScript and CSS files from [unpkg]:

```erb
<!DOCTYPE html>
<html>
  <head>
    <!-- polyfill needed for Uppy and our custom script -->
    <script src="https://unpkg.com/babel-polyfill@6.26.0/dist/polyfill.min.js"></script>
    <!-- tus-js-client that Uppy's Tus plugin will use -->
    <script src="https://unpkg.com/tus-js-client@1.4.5/dist/tus.js"></script>
    <!-- Uppy script -->
    <script src="https://unpkg.com/uppy@0.24.2/dist/uppy.min.js"></script>
    <!-- Uppy stylesheet -->
    <link href="https://unpkg.com/uppy@0.24.2/dist/uppy.min.css" rel="stylesheet" />
  </head>

  <body>
    ...
  </body>
</html>
```

Now we can add the following JavaScript code which will perform direct
uploads to the tus server when the user selects the file, assigning the results
to the hidden attachment field to be submitted:

```js
function fileUpload(fileInput) {
  fileInput.style.display = 'none' // uppy will add its own file input

  var uppy = Uppy.Core({
      id: fileInput.id,
    })
    .use(Uppy.FileInput, {
      target:             fileInput.parentNode,
      allowMultipleFiles: false,
    })
    .use(Uppy.Informer, {
      target: fileInput.parentNode,
    })
    .use(Uppy.StatusBar, {
      target: imagePreview.parentNode,
    })

  uppy.use(Uppy.Tus, {
    endpoint: 'http://localhost:9000/'
  })

  uppy.run()

  uppy.on('upload-success', function (file, data) {
    // construct uploaded file data from the tus URL
    var uploadedFileData = JSON.stringify({
      id: data.url,
      storage: "cache",
      metadata: {
        filename:  file.name,
        size:      file.size,
        mime_type: file.type,
      }
    })

    // set hidden field value to the uploaded file data so that it's submitted with the form as the attachment
    var hiddenInput = fileInput.parentNode.querySelector('.upload-hidden')
    hiddenInput.value = uploadedFileData
    
    // clear Uppy's file input field from selected files
    fileInput.parentNode.querySelector('.uppy-FileInput-input').value = ''
  })

  return uppy
}

document.querySelectorAll('input[type=file]').forEach(function (fileInput) {
  fileUpload(fileInput)
})
```

And that's it, now when a video is selected it will be asynchronously uploaded
to your tus server, and the upload will be automatically resumed in case of any
interruptions. During the upload a nice progress bar will be displayed.

[tus]: https://tus.io
[bucket creation]: https://docs.aws.amazon.com/AmazonS3/latest/dev/walkthrough1.html#walkthrough1-create-bucket
[shrine-tus]: https://github.com/shrinerb/shrine-tus
[tus-ruby-server]: https://github.com/janko-m/tus-ruby-server
[Goliath]: https://github.com/postrank-labs/goliath
[goliath-rack_proxy]: https://github.com/janko-m/goliath-rack_proxy
[Usage]: https://github.com/janko-m/tus-ruby-server#usage
[Expiration]: https://github.com/janko-m/tus-ruby-server#expiration
[Uppy]: https://uppy.io
[tus-js-client]: https://github.com/tus/tus-js-client
[unpkg]: https://unpkg.com