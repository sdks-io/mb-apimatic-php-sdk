
# Update Contact Log Comment

## Structure

`UpdateContactLogComment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | The ID of the contact log comment to be updated. Pass a value of `0` to add a new comment to the contact log. | getId(): ?int | setId(?int id): void |
| `text` | `?string` | Optional | The new text for the comment. | getText(): ?string | setText(?string text): void |

## Example (as JSON)

```json
{
  "Id": 184,
  "Text": "Text8"
}
```

