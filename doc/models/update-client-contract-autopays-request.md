
# Update Client Contract Autopays Request

## Structure

`UpdateClientContractAutopaysRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientContractId` | `?int` | Optional | Client Contract Id | getClientContractId(): ?int | setClientContractId(?int clientContractId): void |
| `autopayStartDate` | `?DateTime` | Optional | Autopay start date | getAutopayStartDate(): ?\DateTime | setAutopayStartDate(?\DateTime autopayStartDate): void |
| `autopayEndDate` | `?DateTime` | Optional | (optional) - Indefinite if not provided | getAutopayEndDate(): ?\DateTime | setAutopayEndDate(?\DateTime autopayEndDate): void |
| `productId` | `?int` | Optional | Product Id to update (optional if contract has only one product) | getProductId(): ?int | setProductId(?int productId): void |
| `replaceWithProductId` | `?int` | Optional | (optional) - Replaces the product with this product | getReplaceWithProductId(): ?int | setReplaceWithProductId(?int replaceWithProductId): void |
| `amount` | `?float` | Optional | Overrides autopay amount or amount that would come from ProductId | getAmount(): ?float | setAmount(?float amount): void |
| `overwriteAllProductIDs` | `?bool` | Optional | (optional) - If true, will update autopays with any productID | getOverwriteAllProductIDs(): ?bool | setOverwriteAllProductIDs(?bool overwriteAllProductIDs): void |

## Example (as JSON)

```json
{
  "ClientContractId": 182,
  "AutopayStartDate": "2016-03-13T12:52:32.123Z",
  "AutopayEndDate": "2016-03-13T12:52:32.123Z",
  "ProductId": 200,
  "ReplaceWithProductId": 120
}
```

