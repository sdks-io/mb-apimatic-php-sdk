
# Get Contact Logs Request

## Structure

`GetContactLogsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `string` | Required | The ID of the client whose contact logs are being requested. | getClientId(): string | setClientId(string clientId): void |
| `startDate` | `?DateTime` | Optional | Filters the results to contact logs created on or after this date.<br /><br>Default: **the current date** | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | Filters the results to contact logs created before this date.<br /><br>Default: **the start date** | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `staffIds` | `?(int[])` | Optional | Filters the results to return contact logs assigned to one or more staff IDs. | getStaffIds(): ?array | setStaffIds(?array staffIds): void |
| `showSystemGenerated` | `?bool` | Optional | When `true`, system-generated contact logs are returned in the results.<br /><br>Default: **false** | getShowSystemGenerated(): ?bool | setShowSystemGenerated(?bool showSystemGenerated): void |
| `typeIds` | `?(int[])` | Optional | Filters the results to contact logs assigned one or more of these type IDs. | getTypeIds(): ?array | setTypeIds(?array typeIds): void |
| `subtypeIds` | `?(int[])` | Optional | Filters the results to contact logs assigned one or more of these subtype IDs. | getSubtypeIds(): ?array | setSubtypeIds(?array subtypeIds): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId4",
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "StaffIds": [
    59
  ],
  "ShowSystemGenerated": false,
  "TypeIds": [
    51,
    52
  ]
}
```

