## Gemfile

Add the following to your Rails app's Gemfile:

```ruby
gem "rails-auth"
```

Then run:

```
$ bundle
```

## Configuration

The `Rails::Auth::ConfigBuilder` module contains methods to configure Rails::Auth for various environments. We'll be adding it to `config/application.rb` and environment-specific configs.

### config/application.rb

```ruby
module MyApp
  class Application < Rails::Application
    [...]

    Rails::Auth::ConfigBuilder.application(config, matchers: { allow_x509_subject: Rails::Auth::X509::Matcher })
  end
end
```

The `application` method accepts the following options:

* `acl_file:` path to the [[Access Control List|Access Control Lists]] file for this app. Defaults to `config/acl.yml`.
* `matchers:` a set of ACL [[matchers]] to use. The above example configures [[X.509]] matchers only.

### config/environments/development.rb

```ruby
Rails.application.configure do
  # Settings specified here will take precedence over those in config/application.rb.

  Rails::Auth::ConfigBuilder.development(config)
end
```

The `development` method accepts the following options:

* `development_credentials:` a hash of simulated credentials to use in the development environment.
* `error_page:` (defaults to `:debug`) enables [[error page middleware|error handling]] for handling AuthZ failures.

### config/environments/test.rb

```ruby
Rails.application.configure do
  # Settings specified here will take precedence over those in config/application.rb.

  Rails::Auth::ConfigBuilder.test(config)
end
```

This middleware takes no options, but configures `Rails.configuration.x.rails_auth.test_credentials` to be injected into the request during tests. This is needed for the [[RSpec Support]]'s `with_credentials` helper method to function correctly.

### config/environments/production.rb

```ruby
Rails.application.configure do
  # Settings specified here will take precedence over those in config/application.rb.

  Rails::Auth::ConfigBuilder.production(config)
end
```

## Controller Methods

Rails::Auth includes a module of helper methods you can use from Rails controllers. Include them like so:

```ruby
class ApplicationController < ActionController::Base
  # Include this in your ApplicationController
  include Rails::Auth::ControllerMethods
end
```

This defines the following methods:

* `#credentials`: obtain a HashWithIndifferentAccess containing all of the credentials that Rails::Auth has extracted using its AuthN middleware.

Below is a larger example of how you can use the `credentials` method in your app:

```ruby
class ApplicationController < ActionController::Base
  # Include this in your ApplicationController
  include Rails::Auth::ControllerMethods

  def x509_certificate_ou
    credentials[:x509].try(:ou)
  end

  def current_username
    # Note: Rails::Auth doesn't provide a middleware to extract this, it's
    # just an example of how you could use it with your own claims-based
    # identity system.
    credentials[:identity_claims].try(:username)
  end
end
```