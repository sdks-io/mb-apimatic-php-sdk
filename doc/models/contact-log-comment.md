
# Contact Log Comment

A contact log comment.

## Structure

`ContactLogComment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | The comment’s ID. | getId(): ?int | setId(?int id): void |
| `text` | `?string` | Optional | The comment’s body text. | getText(): ?string | setText(?string text): void |
| `createdDateTime` | `?DateTime` | Optional | The local time when the comment was created. | getCreatedDateTime(): ?\DateTime | setCreatedDateTime(?\DateTime createdDateTime): void |
| `createdBy` | [`?Staff`](../../doc/models/staff.md) | Optional | The Staff | getCreatedBy(): ?Staff | setCreatedBy(?Staff createdBy): void |

## Example (as JSON)

```json
{
  "Id": 50,
  "Text": "Text4",
  "CreatedDateTime": "2016-03-13T12:52:32.123Z",
  "CreatedBy": {
    "Address": "Address0",
    "AppointmentInstructor": false,
    "AlwaysAllowDoubleBooking": false,
    "Bio": "Bio4",
    "City": "City0"
  }
}
```

