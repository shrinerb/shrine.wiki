[FineUploader](http://fineuploader.com/) is a very mature JavaScript library for client-side uploads, supporting advanced features like concurrent chunking and direct uploads to S3.

Ideally a generic Ruby [server](http://docs.fineuploader.com/branch/master/endpoint_handlers/traditional.html) should be created for FineUploader, which supports all FineUploader features – similar to [tus-ruby-server](https://github.com/janko-m/tus-ruby-server).

In the meanwhile, you can make Shrine's [direct upload endpoint](http://shrinerb.com/rdoc/classes/Shrine/Plugins/DirectUpload.html) compatible with FineUploader by adding `"success": true` to the response. You can do that by creating a Rack middleware and adding it to the Shrine app.

```rb
class FineUploaderResponse
  def initialize(app)
    @app = app
  end

  def call(env)
    status, headers, body = @app.call(env)

    if status == 200
      data = JSON.parse(body[0])
      data['success'] = 'true'
      body[0] = data.to_json
      headers['Content-Length'] = body[0].bytesize
    end

    [status, headers, body]
  end
end

Shrine.plugin :direct_upload
Shrine::UploadEndpoint.use FineUploaderResponse
```