
# Remove Client from Class Request

## Structure

`RemoveClientFromClassRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | The RSSID of the client to remove from the specified class. | getClientId(): ?string | setClientId(?string clientId): void |
| `uniqueClientId` | `?int` | Optional | The Unique Id of the client to remove from the specified class<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId'. If both are provided, the 'UniqueClientId' takes precedence. | getUniqueClientId(): ?int | setUniqueClientId(?int uniqueClientId): void |
| `classId` | `int` | Required | The ID of the class that you want to remove the client from. | getClassId(): int | setClassId(int classId): void |
| `test` | `?bool` | Optional | When `true`, the request ensures that its parameters are valid without affecting real data.<br /><br>When `false`, the request performs as intended and may affect live client data.<br /><br>Default: **false** | getTest(): ?bool | setTest(?bool test): void |
| `sendEmail` | `?bool` | Optional | When `true`, indicates that the client should be sent an email. Depending on the site and client settings, an email may or may not be sent.<br /><br>Default: **false**<br>Note: When the Authorization header is passed and the SendEmail is set to `true`, then an email will be sent.<br>When the Authorization header is passed and the SendEmail is set to `false`, then an email will not be sent.<br>When the Authorization header is not passed and the SendEmail is set to either `true` or `false`, then an email will not be sent. | getSendEmail(): ?bool | setSendEmail(?bool sendEmail): void |
| `lateCancel` | `?bool` | Optional | When `true`, indicates that the client is to be late cancelled from the class.<br /><br>When `false`, indicates that the client is to be early cancelled from the class.<br /><br>Default: **false** | getLateCancel(): ?bool | setLateCancel(?bool lateCancel): void |
| `visitId` | `?int` | Optional | The ID of the client visit that you want to remove from the class.<br>Default: **0** | getVisitId(): ?int | setVisitId(?int visitId): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId8",
  "UniqueClientId": 70,
  "ClassId": 6,
  "Test": false,
  "SendEmail": false,
  "LateCancel": false
}
```

