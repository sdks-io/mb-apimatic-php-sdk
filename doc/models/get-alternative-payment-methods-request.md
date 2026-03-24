
# Get Alternative Payment Methods Request

request object for the GetAlternativePaymentMethods method.

## Structure

`GetAlternativePaymentMethodsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `locationId` | `?int` | Optional | The location ID<br>Default: **null** (Online store location) | getLocationId(): ?int | setLocationId(?int locationId): void |
| `clientId` | `?string` | Optional | The client ID | getClientId(): ?string | setClientId(?string clientId): void |

## Example (as JSON)

```json
{
  "LocationId": 104,
  "ClientId": "ClientId4"
}
```

