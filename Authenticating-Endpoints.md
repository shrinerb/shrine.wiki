If you're using `upload_endpoint`, `presign_endpoint` or `download_endpoint` Shrine plugins, you might want to authenticate requests to these endpoints. For this to be possible, your authentication library needs to be able to perform authentication on the Rack level.

## Rodauth

[Rodauth] is a Rack-based authentication and account management web framework, which can authenticate requests based on the request path. This makes it straightforward to authenticate requests to the Shrine endpoints.

Let's assume we've mounted an `upload_endpoint` to `/upload`:

```rb
# config.ru (Rack)
map "/upload" do
  run Shrine.upload_endpoint(:cache)
end

# OR

# config/routes.rb (Rails)
Rails.application.routes.draw do
  mount Shrine.upload_endpoint(:cache) => "/upload"
end
```

In our Rodauth app we can require authentication for any requests starting with `/upload`:

```rb
plugin :rodauth do
  # ...
end

route do |r|
  r.on "upload" do
    rodauth.require_authentication
  end

  # ...
end
```

## Warden

[Warden] is a Rack-based authentication framework. We can authenticate Shrine endpoints either via a Rack middleware, or using features of our web framework such as `constraints` in Rails.

Let's assume we've mounted an `download_endpoint` to `/attachments`:

```rb
# config.ru (Rack)
map "/attachments" do
  run Shrine.download_endpoint
end

# OR

# config/routes.rb (Rails)
Rails.application.routes.draw do
  mount Shrine.download_endpoint => "/attachments"
end
```

We can now add a Rack middleware that authenticates any requests that start with `/attachments`:

```rb
class Authentication
  def initialize(app)
    @app = app
  end

  def call(env)
    env["warden"].authenticate! if env["PATH_INFO"].start_with?("/attachments")

    @app.call(env)
  end
end

use Authentication
```

This will work on any Rack-based web framework. However, you can probably find simpler alternatives by using features that your web framework provides, such as `constraints` for Rails.

```rb
# config/routes.rb

Rails.application.routes.draw do
  constraints(-> (req) { req.env["warden"].authenticate! }) do
    mount Shrine.download_endpoint => "/attachments"
  end
end
```

## Devise

[Devise] is an authentication solution for Rails built on top of [Warden]. The most common way to authenticate requests with Devise is at the controller level, but Devise also has Rack-based authentication thanks to Warden. 

Let's assume we've mounted a `presign_endpoint` to `/s3/params`:

```rb
# config/routes.rb

Rails.application.routes.draw do
  mount Shrine.presign_endpoint(:cache) => "/s3/params"
end
```

In that case we can add authentication by wrapping the `mount` call in an `authenticate` block:

```rb
# config/routes.rb

Rails.application.routes.draw do
  authenticate do
    mount Shrine.presign_endpoint(:cache) => "/s3/params"
  end
end
```

## Sorcery, Clearance, Authlogic, Knock

[Sorcery], [Clearance], [Knock], and [Authlogic] can all authenticate only at the controller level, so they can't be used to authenticate Shrine endpoints.

## See Also

* [[Adding Direct App Uploads]]
* [[Adding Direct S3 Uploads]]
* [[Adding Resumable Uploads]]

[Rodauth]: https://github.com/jeremyevans/rodauth 
[Devise]: https://github.com/plataformatec/devise
[Warden]: https://github.com/wardencommunity/warden
[Sorcery]: https://github.com/Sorcery/sorcery
[Clearance]: https://github.com/thoughtbot/clearance
[Authlogic]: https://github.com/binarylogic/authlogic
[Knock]: https://github.com/nsarno/knock
