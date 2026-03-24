
# Get Client Formula Notes Request

## Structure

`GetClientFormulaNotesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | The client ID of the client whose formula notes are being requested. | getClientId(): ?string | setClientId(?string clientId): void |
| `appointmentId` | `?int` | Optional | The appointment ID of an appointment in the studio specified in the header of the request. | getAppointmentId(): ?int | setAppointmentId(?int appointmentId): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId6",
  "AppointmentId": 38,
  "Limit": 16,
  "Offset": 82
}
```

