
# Add Promo Code Response

## Structure

`AddPromoCodeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `promoCode` | [`?PromoCode`](../../doc/models/promo-code.md) | Optional | - | getPromoCode(): ?PromoCode | setPromoCode(?PromoCode promoCode): void |

## Example (as JSON)

```json
{
  "PromoCode": {
    "PromotionID": 0,
    "Name": "Name4",
    "Code": "Code4",
    "Active": false,
    "Discount": {
      "Type": "Type6",
      "Amount": 80.68
    }
  }
}
```

