## Installation

Add Shrine to the Gemfile:

```rb
# Gemfile

gem "shrine", "~> 2.11"
```

## Configuration

Create an initializer that will be loaded when your app boots, where you
configure your storage and load initial plugins.

```rb
# config/shrine.rb

require "shrine"
require "shrine/storage/file_system"

Shrine.storages = {
  cache: Shrine::Storage::FileSystem.new("public", prefix: "uploads/cache"),
  store: Shrine::Storage::FileSystem.new("public", prefix: "uploads"),
}

Shrine.plugin :sequel # load integration for the Sequel ORM
Shrine.plugin :cached_attachment_data # for forms
Shrine.plugin :restore_cached_data # refresh metadata when attaching the cached file
```

## Uploader

Create an uploader for the types of files you'll be uploading:

```rb
# uploaders/image_uploader.rb

class ImageUploader < Shrine
end
```

Now add an attachment attribute to your model:

```rb
# models/article.rb

class Article < Sequel::Model
  include ImageUploader::Attachment.new(:cover_photo)
end
```

You'll also need to add the `<attachment>_data` text or JSON column to that
table:

```rb
Sequel.migration do
  change do
    add_column :articles, :cover_photo_data, :text
  end
end
```

## View

In your model form you can now add form fields for the attachment attribute, and
an image tag for the preview:

```erb
<div class="form-group">
  <input type="hidden" name="article[cover_photo]" value="<%= @article.cached_cover_photo_data %>" class="upload-hidden">
  <input type="file" name="article[cover_photo]" class="upload-file">
</div>
<img class="upload-preview">
```

The file field will be used for choosing files, and the hidden field for
storing uploaded file data and retaining it across form redisplays in case
of validation errors.

You should now be able to upload the images via the form, and display them in
your views:

```erb
<img src="<%= @article.cover_photo_url %>" width=500>
```

## Direct upload

We can now add asynchronous direct uploads to the mix. We'll be using a
JavaScript file upload library called [Uppy], along with Shrine's `upload_endpoint`
plugin.

### Upload endpoint

On the server side we'll need to add an endpoint that accept uploads that Uppy
forwards. Shrine's `upload_endpoint` plugin gives you a complete Rack app that
forwards received files to the specified storage. All we need to do is load
the plugin and mount the endpoint to the desired path.

```rb
# config/shrine.rb

# ...
Shrine.plugin :upload_endpoint
```
```rb
# app.rb

class App < Roda
  route do |r|
    r.on "images/upload" do
      r.run ImageUploader.upload_endpoint(:cache)
    end

    # ...
  end
end
```

### Uppy

Now we can setup Uppy to do the direct uploads. The easiest way to install it
is to pull the JavaScript and CSS files from [unpkg]:

```erb
<!DOCTYPE html>
<html>
  <head>
    <script src="https://unpkg.com/babel-polyfill@6.26.0/dist/polyfill.min.js"></script>
    <script src="https://unpkg.com/uppy@0.24.2/dist/uppy.min.js"></script>
    
    <link href="https://unpkg.com/uppy@0.24.2/dist/uppy.min.css" rel="stylesheet" />
  </head>

  <body>
    ...
  </body>
</html>
```

Now we can add the following JavaScript code which will perform direct
uploads to Shrine's upload endpoint when the user selects the file, assigning
the results to the hidden attachment field to be submitted:

```js
function fileUpload(fileInput) {
  var imagePreview = document.querySelector('.image-preview')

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

  uppy.use(Uppy.XHRUpload, {
    endpoint: '/images/upload', // Shrine's upload endpoint
    fieldName: 'file',
    headers: {
      // include rack_csrf token (not needed for Rails apps)
      'X-CSRF-Token': document.querySelector('meta[name=_csrf]').content
    }
  })

  uppy.run()

  uppy.on('upload-success', function (file, data) {
    // show image preview
    imagePreview.src = URL.createObjectURL(file.data)

    // read uploaded file data from the upload endpoint response
    var uploadedFileData = JSON.stringify(data)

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

And that's it, now when a file is selected it will be asynchronously uploaded
to your app. During the upload a nice progress bar will be displayed, and when
the upload finishes an image preview will be shown.

[Uppy]: https://uppy.io
[unpkg]: https://unpkg.com