Let's say you want to store files uploaded by users into different S3 buckets,
depending on each user's region. You can define your buckets in
`Shrine.storages` and use the [`default_storage`][default_storage] plugin to
autoconfigure the correct one:

```rb
Shrine.storages = {
  # ...
  store_us: Shrine::Storage::S3.new(bucket: "myapp-files-us", region: "us-east-1",    ...)
  store_eu: Shrine::Storage::S3.new(bucket: "myapp-files-eu", region: "eu-contral-1", ...)
  # ...
}

Shrine.plugin :default_storage

Shrine::Attacher.default_store do
  :"store_#{record.user.region}"
end
```

If the set of possible storage destinations is not bounded, you can use the
[`dynamic_storage`][dynamic_storage] plugin to dynamically resolve storage
configuration:

```rb
Shrine.plugin :dynamic_storage

Shrine.storage /store_(\w+)/ do |match|
  Shrine::Storage::S3.new(...)
end
```

[default_storage]: https://shrinerb.com/docs/plugins/default_storage
[dynamic_storage]: https://shrinerb.com/docs/plugins/dynamic_storage
