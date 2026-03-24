
# Delete Client Formula Note Request

## Structure

`DeleteClientFormulaNoteRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `string` | Required | The client ID of the client whose formula note needs to be deleted. | getClientId(): string | setClientId(string clientId): void |
| `formulaNoteId` | `int` | Required | The formula note ID for the note to be deleted. | getFormulaNoteId(): int | setFormulaNoteId(int formulaNoteId): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId2",
  "FormulaNoteId": 76,
  "Limit": 196,
  "Offset": 130
}
```

