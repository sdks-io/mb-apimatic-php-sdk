
# Client Membership

## Structure

`ClientMembership`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `restrictedLocations` | [`?(Location[])`](../../doc/models/location.md) | Optional | The locations that the membership is restricted to, if any.<br>Please note that client memberships with location restrictions can only be used to pay for scheduled services at the site to which they belong. Memberships with location restrictions can not be used to pay for scheduled services at other sites within an organization. | getRestrictedLocations(): ?array | setRestrictedLocations(?array restrictedLocations): void |
| `iconCode` | `?string` | Optional | Text code that represents the `MembershipIcon`. | getIconCode(): ?string | setIconCode(?string iconCode): void |
| `membershipId` | `?int` | Optional | The membership's ID. | getMembershipId(): ?int | setMembershipId(?int membershipId): void |
| `activeDate` | `?DateTime` | Optional | The date that this pricing option became active and could be used to pay for services. | getActiveDate(): ?\DateTime | setActiveDate(?\DateTime activeDate): void |
| `count` | `?int` | Optional | The number of service sessions this pricing option contained when first purchased. | getCount(): ?int | setCount(?int count): void |
| `current` | `?bool` | Optional | When `true`, there are service sessions remaining on the pricing option that can be used pay for the current session.<br /><br>When `false`, the client cannot use this pricing option to pay for other services. | getCurrent(): ?bool | setCurrent(?bool current): void |
| `expirationDate` | `?DateTime` | Optional | The date when the pricing option expires and can no longer be used to pay for services, even if unused service sessions remain on the option; expressed as UTC. | getExpirationDate(): ?\DateTime | setExpirationDate(?\DateTime expirationDate): void |
| `id` | `?int` | Optional | The unique ID assigned to this pricing option, specific to when it was purchased by the client. | getId(): ?int | setId(?int id): void |
| `productId` | `?int` | Optional | The unique ID of this pricing option, not specific to any client's purchase of it. | getProductId(): ?int | setProductId(?int productId): void |
| `name` | `?string` | Optional | The name of this pricing option. | getName(): ?string | setName(?string name): void |
| `paymentDate` | `?DateTime` | Optional | The date on which the client paid for this pricing option. | getPaymentDate(): ?\DateTime | setPaymentDate(?\DateTime paymentDate): void |
| `program` | [`?Program`](../../doc/models/program.md) | Optional | - | getProgram(): ?Program | setProgram(?Program program): void |
| `remaining` | `?int` | Optional | The number of service sessions remaining in the pricing option that can still be used. | getRemaining(): ?int | setRemaining(?int remaining): void |
| `siteId` | `?int` | Optional | The ID of the subscriber site associated with this pricing option. | getSiteId(): ?int | setSiteId(?int siteId): void |
| `action` | [`?string(Action1Enum)`](../../doc/models/action-1-enum.md) | Optional | The action taken. | getAction(): ?string | setAction(?string action): void |
| `clientID` | `?string` | Optional | The Client ID assigned to this pricing option, specific to when it was purchased by the client. | getClientID(): ?string | setClientID(?string clientID): void |
| `returned` | `?bool` | Optional | Identification for purchased service is returned or not. | getReturned(): ?bool | setReturned(?bool returned): void |

## Example (as JSON)

```json
{
  "RestrictedLocations": [
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs0",
        "AdditionalImageURLs9"
      ],
      "Address": "Address4",
      "Address2": "Address26",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription0"
    },
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs0",
        "AdditionalImageURLs9"
      ],
      "Address": "Address4",
      "Address2": "Address26",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription0"
    },
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs0",
        "AdditionalImageURLs9"
      ],
      "Address": "Address4",
      "Address2": "Address26",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription0"
    }
  ],
  "IconCode": "IconCode0",
  "MembershipId": 214,
  "ActiveDate": "2016-03-13T12:52:32.123Z",
  "Count": 214
}
```

