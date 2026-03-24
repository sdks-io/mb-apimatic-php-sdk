
# Get Contact Log Types Request

## Structure

`GetContactLogTypesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `contactLogTypeId` | `?int` | Optional | The requested ContactLogType ID.<br>Default: **all** IDs that the authenticated user’s access level allows. | getContactLogTypeId(): ?int | setContactLogTypeId(?int contactLogTypeId): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "ContactLogTypeId": 110,
  "Limit": 206,
  "Offset": 16
}
```

