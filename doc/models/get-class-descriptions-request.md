
# Get Class Descriptions Request

## Structure

`GetClassDescriptionsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `classDescriptionId` | `?int` | Optional | The ID of the requested client. | getClassDescriptionId(): ?int | setClassDescriptionId(?int classDescriptionId): void |
| `programIds` | `?(int[])` | Optional | A list of requested program IDs. | getProgramIds(): ?array | setProgramIds(?array programIds): void |
| `startClassDateTime` | `?DateTime` | Optional | Filters the results to class descriptions for scheduled classes that happen on or after the given date and time. | getStartClassDateTime(): ?\DateTime | setStartClassDateTime(?\DateTime startClassDateTime): void |
| `endClassDateTime` | `?DateTime` | Optional | Filters the results to class descriptions for scheduled classes that happen before the given date and time. | getEndClassDateTime(): ?\DateTime | setEndClassDateTime(?\DateTime endClassDateTime): void |
| `staffId` | `?int` | Optional | Filters results to class descriptions for scheduled classes taught by the given staff member. | getStaffId(): ?int | setStaffId(?int staffId): void |
| `locationId` | `?int` | Optional | Filters results to classes descriptions for schedule classes as the given location. | getLocationId(): ?int | setLocationId(?int locationId): void |
| `includeInactive` | `?bool` | Optional | Includes inactive class descriptions, defaulting to true. When set to false, it filters out inactive class descriptions. | getIncludeInactive(): ?bool | setIncludeInactive(?bool includeInactive): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "ClassDescriptionId": 242,
  "ProgramIds": [
    186,
    187,
    188
  ],
  "StartClassDateTime": "2016-03-13T12:52:32.123Z",
  "EndClassDateTime": "2016-03-13T12:52:32.123Z",
  "StaffId": 136
}
```

