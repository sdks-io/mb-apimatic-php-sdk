
# Add on Small

## Structure

`AddOnSmall`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | The unique ID of the appointment add-on booking. | getId(): ?int | setId(?int id): void |
| `name` | `?string` | Optional | The name of the appointment add-on. | getName(): ?string | setName(?string name): void |
| `staffId` | `?int` | Optional | The ID of the staff member providing the service for this add-on. | getStaffId(): ?int | setStaffId(?int staffId): void |
| `typeId` | `?int` | Optional | The ID of the session type of this appointment. | getTypeId(): ?int | setTypeId(?int typeId): void |

## Example (as JSON)

```json
{
  "Id": 84,
  "Name": "Name6",
  "StaffId": 94,
  "TypeId": 234
}
```

