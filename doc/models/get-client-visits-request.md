
# Get Client Visits Request

## Structure

`GetClientVisitsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | The ID of the requested client. | getClientId(): ?string | setClientId(?string clientId): void |
| `uniqueClientId` | `?int` | Optional | The unique ID of the requested client.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId'. If both are provided, the 'UniqueClientId' takes precedence. | getUniqueClientId(): ?int | setUniqueClientId(?int uniqueClientId): void |
| `clientAssociatedSitesOffset` | `?int` | Optional | The number of sites to skip when returning the site associated with a client. | getClientAssociatedSitesOffset(): ?int | setClientAssociatedSitesOffset(?int clientAssociatedSitesOffset): void |
| `crossRegionalLookup` | `?bool` | Optional | When `true`, indicates that past and scheduled client visits across all sites in the region are returned.<br /><br>When `false`, indicates that only visits at the current site are returned. | getCrossRegionalLookup(): ?bool | setCrossRegionalLookup(?bool crossRegionalLookup): void |
| `endDate` | `?DateTime` | Optional | The date past which class visits are not returned.<br>Default: **today's date** | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `startDate` | `?DateTime` | Optional | The date before which class visits are not returned.<br>Default: **the end date** | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `unpaidsOnly` | `?bool` | Optional | When `true`, indicates that only visits that have not been paid for are returned.<br /><br>When `false`, indicates that all visits are returned, regardless of whether they have been paid for.<br /><br>Default: **false** | getUnpaidsOnly(): ?bool | setUnpaidsOnly(?bool unpaidsOnly): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId0",
  "UniqueClientId": 70,
  "ClientAssociatedSitesOffset": 92,
  "CrossRegionalLookup": false,
  "EndDate": "2016-03-13T12:52:32.123Z"
}
```

