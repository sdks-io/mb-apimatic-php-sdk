
# Get Resources Request

## Structure

`GetResourcesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `resourceIds` | `?(int[])` | Optional | Filter on resourceIds | getResourceIds(): ?array | setResourceIds(?array resourceIds): void |
| `locationIds` | `?(int[])` | Optional | Filter by location ids (optional) | getLocationIds(): ?array | setLocationIds(?array locationIds): void |
| `scheduleTypes` | [`?(string(ScheduleType4Enum)[])`](../../doc/models/schedule-type-4-enum.md) | Optional | Filter by schedule types (optional) | getScheduleTypes(): ?array | setScheduleTypes(?array scheduleTypes): void |
| `programIds` | `?(int[])` | Optional | Filter by program ids (optional) | getProgramIds(): ?array | setProgramIds(?array programIds): void |
| `includeInactive` | `?bool` | Optional | Enable to include inactive | getIncludeInactive(): ?bool | setIncludeInactive(?bool includeInactive): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "ResourceIds": [
    220
  ],
  "LocationIds": [
    226,
    227,
    228
  ],
  "ScheduleTypes": [
    "Enrollment",
    "Appointment",
    "Resource"
  ],
  "ProgramIds": [
    248,
    249
  ],
  "IncludeInactive": false
}
```

