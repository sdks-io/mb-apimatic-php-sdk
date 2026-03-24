
# Purchase Contract Response

Response model for POST PurchaseContract endpoint

## Structure

`PurchaseContractResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | The ID of the client who is purchasing the contract. | getClientId(): ?string | setClientId(?string clientId): void |
| `uniqueClientId` | `?int` | Optional | The Unique ID of the client who is purchasing the contract. | getUniqueClientId(): ?int | setUniqueClientId(?int uniqueClientId): void |
| `locationId` | `?int` | Optional | The ID of the location where the contract is being purchased. | getLocationId(): ?int | setLocationId(?int locationId): void |
| `contractId` | `?int` | Optional | The ID of the general contract being purchased. | getContractId(): ?int | setContractId(?int contractId): void |
| `clientContractId` | `?int` | Optional | The ID of the specific contract being purchased by this specific client, not to be confused with the `ContractId`, which refers to a general contract that the business offers. | getClientContractId(): ?int | setClientContractId(?int clientContractId): void |
| `totals` | [`?PurchaseContractResponseTotals`](../../doc/models/purchase-contract-response-totals.md) | Optional | Totals for the purchase | getTotals(): ?PurchaseContractResponseTotals | setTotals(?PurchaseContractResponseTotals totals): void |
| `paymentProcessingFailures` | [`?(PaymentProcessingFailure[])`](../../doc/models/payment-processing-failure.md) | Optional | Contains information only if SCA challenge is indicated. | getPaymentProcessingFailures(): ?array | setPaymentProcessingFailures(?array paymentProcessingFailures): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId6",
  "UniqueClientId": 252,
  "LocationId": 80,
  "ContractId": 10,
  "ClientContractId": 216
}
```

