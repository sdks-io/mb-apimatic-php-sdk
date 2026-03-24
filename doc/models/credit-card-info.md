
# Credit Card Info

Information about an individual credit card

## Structure

`CreditCardInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `creditCardNumber` | `?string` | Optional | - | getCreditCardNumber(): ?string | setCreditCardNumber(?string creditCardNumber): void |
| `expMonth` | `?string` | Optional | - | getExpMonth(): ?string | setExpMonth(?string expMonth): void |
| `expYear` | `?string` | Optional | - | getExpYear(): ?string | setExpYear(?string expYear): void |
| `billingName` | `?string` | Optional | - | getBillingName(): ?string | setBillingName(?string billingName): void |
| `billingAddress` | `?string` | Optional | - | getBillingAddress(): ?string | setBillingAddress(?string billingAddress): void |
| `billingCity` | `?string` | Optional | - | getBillingCity(): ?string | setBillingCity(?string billingCity): void |
| `billingState` | `?string` | Optional | - | getBillingState(): ?string | setBillingState(?string billingState): void |
| `billingPostalCode` | `?string` | Optional | - | getBillingPostalCode(): ?string | setBillingPostalCode(?string billingPostalCode): void |
| `saveInfo` | `?bool` | Optional | - | getSaveInfo(): ?bool | setSaveInfo(?bool saveInfo): void |
| `cardId` | `?string` | Optional | Card Id of a stored instruments card | getCardId(): ?string | setCardId(?string cardId): void |
| `cVV` | `?string` | Optional | CVV of the card | getCVV(): ?string | setCVV(?string cVV): void |

## Example (as JSON)

```json
{
  "CreditCardNumber": "CreditCardNumber4",
  "ExpMonth": "ExpMonth6",
  "ExpYear": "ExpYear4",
  "BillingName": "BillingName0",
  "BillingAddress": "BillingAddress2"
}
```

