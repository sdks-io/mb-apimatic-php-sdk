# Pricing Option

```php
$pricingOptionController = $client->getPricingOptionController();
```

## Class Name

`PricingOptionController`


# Update Pricing Option

Update Pricing Option data such as name, details, price, discontinued using PricingOptionId(product id)

```php
function updatePricingOption(
    string $version,
    UpdatePricingOptionRequest $request,
    string $siteId,
    ?string $authorization = null
): array
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdatePricingOptionRequest`](../../doc/models/update-pricing-option-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `?string` | Header, Optional | A staff user authorization token. |

## Response Type

`array`

## Example Usage

```php
$version = '6';

$request = UpdatePricingOptionRequestBuilder::init(
    16.72
)
    ->name('Name6')
    ->price(195.96)
    ->onlinePrice(230.48)
    ->count(242)
    ->sellOnline(false)
    ->build();

$siteId = '-99';

$authorization = 'authorization6';

$pricingOptionController = $client->getPricingOptionController();

try {
    $result = $pricingOptionController->updatePricingOption(
        $version,
        $request,
        $siteId,
        $authorization
    );
    echo 'array:';
    var_dump($result);
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```

