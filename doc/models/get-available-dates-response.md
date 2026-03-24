
# Get Available Dates Response

## Structure

`GetAvailableDatesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `availableDates` | `?(DateTime[])` | Optional | A list of dates where scheduled appointment availability was found after applying request filters. | getAvailableDates(): ?array | setAvailableDates(?array availableDates): void |

## Example (as JSON)

```json
{
  "AvailableDates": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ]
}
```

