
# Get Resource Availabilities Request

## Structure

`GetResourceAvailabilitiesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `?DateTime` | Optional | Start time | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | End date. If default, StartDate is used. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `resourceIds` | `?(int[])` | Optional | Filter on resourceIds | getResourceIds(): ?array | setResourceIds(?array resourceIds): void |
| `locationIds` | `?(int[])` | Optional | Filter by location ids (optional) | getLocationIds(): ?array | setLocationIds(?array locationIds): void |
| `scheduleTypes` | [`?(string(ScheduleType4Enum)[])`](../../doc/models/schedule-type-4-enum.md) | Optional | Filter by schedule types (optional) | getScheduleTypes(): ?array | setScheduleTypes(?array scheduleTypes): void |
| `programIds` | `?(int[])` | Optional | Filter by program ids (optional) | getProgramIds(): ?array | setProgramIds(?array programIds): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "ResourceIds": [
    52,
    53
  ],
  "LocationIds": [
    210,
    211
  ],
  "ScheduleTypes": [
    "All",
    "Class"
  ]
}
```

