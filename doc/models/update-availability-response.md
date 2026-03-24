
# Update Availability Response

This is the update avaialability response

## Structure

`UpdateAvailabilityResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `staffMembers` | [`?(Staff[])`](../../doc/models/staff.md) | Optional | This is the success list of the trainer availability | getStaffMembers(): ?array | setStaffMembers(?array staffMembers): void |
| `errors` | [`?(ApiError[])`](../../doc/models/api-error.md) | Optional | - | getErrors(): ?array | setErrors(?array errors): void |

## Example (as JSON)

```json
{
  "StaffMembers": [
    {
      "Address": "Address2",
      "AppointmentInstructor": false,
      "AlwaysAllowDoubleBooking": false,
      "Bio": "Bio6",
      "City": "City2"
    },
    {
      "Address": "Address2",
      "AppointmentInstructor": false,
      "AlwaysAllowDoubleBooking": false,
      "Bio": "Bio6",
      "City": "City2"
    }
  ],
  "Errors": [
    {
      "Message": "Message0",
      "Code": "Code4"
    }
  ]
}
```

