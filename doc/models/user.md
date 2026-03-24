
# User

## Structure

`User`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | The user’s ID at the business. This is always 0 for Admin and Owner type users. | getId(): ?int | setId(?int id): void |
| `firstName` | `?string` | Optional | The user’s first name. | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | The user’s last name. | getLastName(): ?string | setLastName(?string lastName): void |
| `type` | `?string` | Optional | The user’s type. Possible values are:<br><br>* Staff<br>* Owner<br>* Admin | getType(): ?string | setType(?string type): void |

## Example (as JSON)

```json
{
  "Id": 116,
  "FirstName": "FirstName8",
  "LastName": "LastName2",
  "Type": "Type6"
}
```

