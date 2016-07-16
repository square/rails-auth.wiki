Rails::Auth is designed to support microservice ecosystems identified by [X.509 Certificates](https://en.wikipedia.org/wiki/X.509). This provides strong cryptographic authentication when used in conjunction with [HTTPS](https://en.wikipedia.org/wiki/HTTPS). To use Rails::Auth in this capacity, you will need to set up an internal [certificate authority](https://en.wikipedia.org/wiki/Certificate_authority) (using e.g. [cfssl](https://github.com/cloudflare/cfssl)) and then create an X.509 certificate for each microservice in your infrastructure.

To enable X.509 support in Rails::Auth, pass in the `Rails::Auth::X509::Matcher` class when creating your [[Access Control List|Access Control Lists]] object, along with a key name you'll use in your ACL like `allow_x509_subject`):

```ruby
acl = Rails::Auth::ACL.from_yaml(
  Rails.root.join("config/acl.yaml").read,
  matchers: { allow_x509_subject: Rails::Auth::X509::Matcher }
)
```

Now when you define your ACL, you can restrict access to particular routes based on the client's X.509 certificate:

```yaml
---
- resources:
  - method: ALL
    path: /foo/bar/.*
  allow_x509_subject:
    ou: ponycopter
```