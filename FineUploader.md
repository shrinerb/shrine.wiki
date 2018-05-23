**It's highly recommended that you use [Uppy](https://uppy.io) instead of FineUploader.**

[FineUploader](http://fineuploader.com/) is a very mature JavaScript library for client-side uploads, supporting advanced features like concurrent chunking and direct uploads to S3.

Ideally a generic Ruby [server](http://docs.fineuploader.com/branch/master/endpoint_handlers/traditional.html) should be created for FineUploader, which supports all FineUploader features – similar to [tus-ruby-server](https://github.com/janko-m/tus-ruby-server).

In the meanwhile, you can make Shrine's [upload endpoint](http://shrinerb.com/rdoc/classes/Shrine/Plugins/UploadEndpoint.html) compatible with FineUploader by adding `"success": true` to the response JSON:

```rb
plugin :direct_upload, rack_response: -> (uploaded_file, request) do
  [200, {"Content-Type" => "application/json"}, [{success: true, uploaded_file: uploaded_file.data}.to_json]]
end
```

## See Also

* [[Adding Direct App Uploads]]
* [[Adding Direct S3 Uploads]]
* [[Adding Resumable Uploads]]