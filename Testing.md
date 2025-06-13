## Filters for testing

Filter | Description
------ | ------
woocommerce_gla_enable_debug_logging | Enable debug logging (default true)
woocommerce_gla_enable_reports | Enable the report tab (default true)
woocommerce_gla_enable_connection_test | Show the Connection Test page
woocommerce_gla_ready_for_syncing | Allow syncing using a different URL then used for onboarding

Example code snippet to enable one of these features:

```
add_filter( 'woocommerce_enable_gla_connection_test', '__return_true' );
```

## Mocking

* [Mocking responses for development & testing](https://github.com/woocommerce/google-listings-and-ads/blob/develop/tests/mocks/mocking.md)
* [Using a proxy for mocked data](https://github.com/woocommerce/google-listings-and-ads/blob/develop/tests/proxy/README.md)
