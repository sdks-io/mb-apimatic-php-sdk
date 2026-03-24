
# Getting Started with MINDBODY Public API

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "mb-apimatic/mb-apimatic-sdk:1.0.0"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "mb-apimatic/mb-apimatic-sdk": "1.0.0"
}
```

You can also view the package at:
https://packagist.org/packages/mb-apimatic/mb-apimatic-sdk#1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| customHeaderAuthenticationCredentials | [`CustomHeaderAuthenticationCredentials`](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

```php
use MINDBODYPublicAPILib\Authentication\CustomHeaderAuthenticationCredentialsBuilder;
use MINDBODYPublicAPILib\MINDBODYPublicAPIClientBuilder;

$client = MINDBODYPublicAPIClientBuilder::init()
    ->customHeaderAuthenticationCredentials(
        CustomHeaderAuthenticationCredentialsBuilder::init(
            'API-Key'
        )
    )
    ->build();
```

## Authorization

This API uses the following authentication schemes.

* [`API-Key (Custom Header Signature)`](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)

## List of APIs

* [Appointment](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/appointment.md)
* [Class](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/class.md)
* [Client](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/client.md)
* [Cross Site](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/cross-site.md)
* [Enrollment](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/enrollment.md)
* [Payroll](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/payroll.md)
* [Pick a Spot](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/pick-a-spot.md)
* [Pricing Option](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/pricing-option.md)
* [Sale](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/sale.md)
* [Site](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/site.md)
* [Staff](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/staff.md)
* [User Token](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/controllers/user-token.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/http-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/mb-apimatic-php-sdk/tree/1.0.0/doc/api-exception.md)

