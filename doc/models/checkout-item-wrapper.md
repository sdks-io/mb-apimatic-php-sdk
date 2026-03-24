
# Checkout Item Wrapper

## Structure

`CheckoutItemWrapper`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `item` | [`?CheckoutItem`](../../doc/models/checkout-item.md) | Optional | - | getItem(): ?CheckoutItem | setItem(?CheckoutItem item): void |
| `salesNotes` | `?string` | Optional | Sales Notes for the product | getSalesNotes(): ?string | setSalesNotes(?string salesNotes): void |
| `discountAmount` | `?float` | Optional | The amount the item is discounted. This parameter is ignored for packages. | getDiscountAmount(): ?float | setDiscountAmount(?float discountAmount): void |
| `appointmentBookingRequests` | [`?(CheckoutAppointmentBookingRequest[])`](../../doc/models/checkout-appointment-booking-request.md) | Optional | A list of appointments to be booked then paid for by this item. This parameter applies only to pricing option items. | getAppointmentBookingRequests(): ?array | setAppointmentBookingRequests(?array appointmentBookingRequests): void |
| `enrollmentIds` | `?(int[])` | Optional | A list of enrollment IDs that this item is to pay for. This parameter applies only to pricing option items. | getEnrollmentIds(): ?array | setEnrollmentIds(?array enrollmentIds): void |
| `classIds` | `?(int[])` | Optional | A list of class IDs that this item is to pay for. This parameter applies only to pricing option items. | getClassIds(): ?array | setClassIds(?array classIds): void |
| `courseIds` | `?(int[])` | Optional | A list of course IDs that this item is to pay for. This parameter applies only to pricing option items. | getCourseIds(): ?array | setCourseIds(?array courseIds): void |
| `visitIds` | `?(int[])` | Optional | A list of visit IDs that this item is to pay for. This parameter applies only to pricing option items. | getVisitIds(): ?array | setVisitIds(?array visitIds): void |
| `appointmentIds` | `?(int[])` | Optional | A list of appointment IDs that this item is to reconcile. | getAppointmentIds(): ?array | setAppointmentIds(?array appointmentIds): void |
| `id` | `?int` | Optional | The item’s unique ID within the cart. | getId(): ?int | setId(?int id): void |
| `quantity` | `?int` | Optional | The number of this item to be purchased. | getQuantity(): ?int | setQuantity(?int quantity): void |

## Example (as JSON)

```json
{
  "Item": {
    "Type": "Type2",
    "Metadata": {
      "key0": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  },
  "SalesNotes": "SalesNotes8",
  "DiscountAmount": 177.3,
  "AppointmentBookingRequests": [
    {
      "StaffId": 16,
      "LocationId": 66,
      "SessionTypeId": 166,
      "Resources": [
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        }
      ],
      "StartDateTime": "2016-03-13T12:52:32.123Z"
    },
    {
      "StaffId": 16,
      "LocationId": 66,
      "SessionTypeId": 166,
      "Resources": [
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        }
      ],
      "StartDateTime": "2016-03-13T12:52:32.123Z"
    },
    {
      "StaffId": 16,
      "LocationId": 66,
      "SessionTypeId": 166,
      "Resources": [
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        },
        {
          "Id": 216,
          "Name": "Name6"
        }
      ],
      "StartDateTime": "2016-03-13T12:52:32.123Z"
    }
  ],
  "EnrollmentIds": [
    19
  ]
}
```

