
# Delete Contact Log Request

## Structure

`DeleteContactLogRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `string` | Required | The client ID of the client whose Contact Log is being deleted. | getClientId(): string | setClientId(string clientId): void |
| `contactLogId` | `int` | Required | The Contact Log ID. | getContactLogId(): int | setContactLogId(int contactLogId): void |
| `test` | `?bool` | Optional | When `true`, indicates that this is a test request and no data is inserted into the subscriber’s database.<br>When `false`, the database is updated. | getTest(): ?bool | setTest(?bool test): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId4",
  "ContactLogId": 218,
  "Test": false
}
```

