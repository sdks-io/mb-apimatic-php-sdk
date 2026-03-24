
# Get Mobile Providers Response

Get Mobile Providers Response Object

## Structure

`GetMobileProvidersResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `mobileProviders` | [`?(MobileProvider[])`](../../doc/models/mobile-provider.md) | Optional | A list of mobile providers. | getMobileProviders(): ?array | setMobileProviders(?array mobileProviders): void |

## Example (as JSON)

```json
{
  "MobileProviders": [
    {
      "Id": 106,
      "Active": false,
      "ProviderName": "ProviderName2",
      "ProviderAddress": "ProviderAddress8"
    },
    {
      "Id": 106,
      "Active": false,
      "ProviderName": "ProviderName2",
      "ProviderAddress": "ProviderAddress8"
    },
    {
      "Id": 106,
      "Active": false,
      "ProviderName": "ProviderName2",
      "ProviderAddress": "ProviderAddress8"
    }
  ]
}
```

