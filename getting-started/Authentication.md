# Authentication

If your Elasticsearch server requires some form of authentication, you may need to customize how SearchPress communicates with your Elasticsearch server.

## `SP_API` Singleton

SearchPress' API class is a [singleton](https://en.wikipedia.org/wiki/Singleton_pattern), `SP_API` with a function of the same name to reference the singleton instance, `SP_API()`. It uses the [WordPress HTTP API](https://codex.wordpress.org/HTTP_API) to make its requests, and stores the default request arguments in a property `$request_defaults`. In your code, modifying these defaults is as easy as manipulating that property, `SP_API()->request_defaults`. It's important to do this once SearchPress has loaded, but before it runs any code of its own, so SearchPress provides an action for exactly that point in time: `searchpress_loaded`.

## Authorization Headers

To set the `Authorization` header, you would simply modify `SP_API()->request_defaults['headers']['Authorization']` and add your relevant authentication token.

### Basic Auth Example

Here is an example of a very common task, setting the Authorization header to communicate with an Elasticsearch server protected by basic authentication:

```php
add_action( 'searchpress_loaded', function() {
	SP_API()->request_defaults['headers']['Authorization'] = 'Basic ' . base64_encode( 'username:password' );
}
```

Keep in mind that this will manipulate all SearchPress requests in every environment this code exists. If your local, staging, test, and production environments use different Elasticsearch servers with different authentication, you'll need to add logic to determine the environment and set the headers accordingly.
