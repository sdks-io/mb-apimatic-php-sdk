
# Get Reservation Response

Contains information about the get reservation response

## Structure

`GetReservationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reservations` | [`?(Reservation[])`](../../doc/models/reservation.md) | Optional | Contains information about the reservation details. | getReservations(): ?array | setReservations(?array reservations): void |
| `pagination` | [`?Pagination`](../../doc/models/pagination.md) | Optional | Contains information about the pagination used. | getPagination(): ?Pagination | setPagination(?Pagination pagination): void |
| `responseDetails` | [`?ResponseDetails`](../../doc/models/response-details.md) | Optional | Contains information about the response message detail. | getResponseDetails(): ?ResponseDetails | setResponseDetails(?ResponseDetails responseDetails): void |

## Example (as JSON)

```json
{
  "Reservations": [
    {
      "ReservationId": "ReservationId0",
      "ReservationExternalId": "ReservationExternalId6",
      "ClassId": "ClassId6",
      "ClassExternalId": "ClassExternalId6",
      "MemberExternalId": "MemberExternalId6"
    }
  ],
  "Pagination": {
    "PageNumber": 54,
    "PageSize": 136,
    "TotalResultCount": 152,
    "TotalPageCount": 222
  },
  "ResponseDetails": {
    "Status": "Status2",
    "TransactionId": "TransactionId4",
    "Message": "Message0"
  }
}
```

