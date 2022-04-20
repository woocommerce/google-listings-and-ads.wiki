## Filters for testing

Filter | Description
------ | ------
gla_enable_debug_logging | Enable debug logging (default true)
gla_enable_reports | Enable the report tab
gla_enable_connection_test | Show the Connection Test page

Example code snippet to enable one of these features:

```
add_filter( 'gla_enable_reports', '__return_true' );
```

## Mocking

* [Mocking responses for development & testing](https://github.com/woocommerce/google-listings-and-ads/blob/develop/tests/mocks/mocking.md)
* [Using a proxy for mocked data](https://github.com/woocommerce/google-listings-and-ads/blob/develop/tests/proxy/proxy.md)
