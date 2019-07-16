In order to increase availability of uploaded files, you might decide you want
to mirror uploads from your primary storage to a secondary storage. You can
implement this using the [`instrumentation`][instrumentation] plugin, which
allows you to hook into different events like upload or deletion.

Here is an example of mirroring uploads from AWS S3 to Google Cloud Storage
in a background job:

```rb
Shrine.plugin :instrumentation

Shrine.storages = {
  cache:  Shrine::Storage::S3.new(...),
  store:  Shrine::Storage::S3.new(...),
  mirror: Shrine::Storage::GoogleCloudStorage.new(...),
}

Shrine.plugin :instrumentation

Shrine.subscribe(:upload) do |event|
  next if event[:storage] != :store # mirror only uploads on permanent storage

  Attachment::MirrorUpload.perform_async(
    event[:uploader],
    event[:location],
    event[:storage],
    :mirror,
  )
end

Shrine.subscribe(:delete) do |event|
  next if event[:storage] != :store # mirror only deletes on permanent storage

  Attachment::MirrorDelete.perform_async(
    event[:uploader],
    event[:location],
    event[:storage],
    :mirror,
  )
end
```
```rb
module Attachment
  class MirrorUpload
    include Sidekiq::Worker

    def perform(uploader_class, location, source_storage, mirror_storage)
      uploader_class = Object.const_get(uploader_class)
      uploaded_file = uploader_class.uploaded_file("storage" => source_storage, "id" => location)
      uploaded_file.download do |file|
        uploader_class.upload(file, mirror_storage, location: location)
      end
    end
  end
end
```
```rb
module Attachment
  class MirrorDelete
    include Sidekiq::Worker

    def perform(uploader_class, location, source_storage, mirror_storage)
       uploader_class = Object.const_get(uploader_class)
       uploaded_file = uploader_class.uploaded_file("storage" => mirror_storage, "id" => location)
       uploaded_file.delete
    end
  end
end
```

[instrumentation]: https://github.com/shrinerb/shrine/blob/master/doc/plugins/instrumentation.md
