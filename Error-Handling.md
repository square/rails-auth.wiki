Rails::Auth includes two different middlewares for rendering error responses: one for debugging, and one intended for production environments which renders a static 403 page (or corresponding JSON response).

## Debug Page

The `Rails::Auth::ErrorPage::DebugMiddleware` provides a rich inspector for why access was denied:

![Debug Page](https://github.com/square/rails-auth/blob/master/images/debug_error_page.png?raw=true)

## Static Page

The `Rails::Auth::ErrorPage::Middleware` renders a static HTML page and/or JSON response in the event of an authorization failure.

