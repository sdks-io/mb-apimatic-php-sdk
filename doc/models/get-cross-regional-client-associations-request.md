
# Get Cross Regional Client Associations Request

## Structure

`GetCrossRegionalClientAssociationsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `uniqueClientId` | `?int` | Optional | Looks up the cross regional associations by the unique client’s ID.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId' OR the 'Email'.<br>'UniqueClientId' takes precedence when provided. If not, but both 'ClientId' and 'Email' are provided, 'ClientId' is used by default. | getUniqueClientId(): ?int | setUniqueClientId(?int uniqueClientId): void |
| `clientId` | `?string` | Optional | Looks up the cross regional associations by the client’s ID. | getClientId(): ?string | setClientId(?string clientId): void |
| `email` | `?string` | Optional | Looks up the cross regional associations by the client’s email address. | getEmail(): ?string | setEmail(?string email): void |
| `firstName` | `?string` | Optional | First name (used for email queries) | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | Last name (used for email queries) | getLastName(): ?string | setLastName(?string lastName): void |
| `v2` | `?bool` | Optional | Use newer method | getV2(): ?bool | setV2(?bool v2): void |
| `excludeInactiveSites` | `?bool` | Optional | Used to exclude inactive and deleted sites from the results.<br>When this flag is set to `true`, client profiles associated with inactive and deleted sites are not getting returned.<br>When this flag is set to `false`,client profiles associated with inactive and deleted sites are getting returned.<br>Default: **true** | getExcludeInactiveSites(): ?bool | setExcludeInactiveSites(?bool excludeInactiveSites): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "UniqueClientId": 160,
  "ClientId": "ClientId8",
  "Email": "Email0",
  "FirstName": "FirstName0",
  "LastName": "LastName0"
}
```

