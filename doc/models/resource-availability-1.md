
# Resource Availability 1

An availability of a resource

## Structure

`ResourceAvailability1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `resourceId` | `?int` | Optional | Id | getResourceId(): ?int | setResourceId(?int resourceId): void |
| `startDateTime` | `?DateTime` | Optional | Starts | getStartDateTime(): ?\DateTime | setStartDateTime(?\DateTime startDateTime): void |
| `endDateTime` | `?DateTime` | Optional | Ends | getEndDateTime(): ?\DateTime | setEndDateTime(?\DateTime endDateTime): void |
| `sessionTypeIds` | `?(int[])` | Optional | List of SessionTypeIds that this availability is restricted to. If empty, no restrictions. | getSessionTypeIds(): ?array | setSessionTypeIds(?array sessionTypeIds): void |
| `programIds` | `?(int[])` | Optional | List of ProgramIds that this availability is restricted to. If empty, no restrictions. | getProgramIds(): ?array | setProgramIds(?array programIds): void |

## Example (as JSON)

```json
{
  "ResourceId": 172,
  "StartDateTime": "2016-03-13T12:52:32.123Z",
  "EndDateTime": "2016-03-13T12:52:32.123Z",
  "SessionTypeIds": [
    106,
    107
  ],
  "ProgramIds": [
    16,
    17,
    18
  ]
}
```

