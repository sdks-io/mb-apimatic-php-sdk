
# Custom Header Signature



Documentation for accessing and setting credentials for API-Key.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| API-Key | `string` | API Key Authentication | `aPIKey` | `getAPIKey()` |



**Note:** Auth credentials can be set using `CustomHeaderAuthenticationCredentialsBuilder::init()` in `customHeaderAuthenticationCredentials` method in the client builder and accessed through `getCustomHeaderAuthenticationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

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


