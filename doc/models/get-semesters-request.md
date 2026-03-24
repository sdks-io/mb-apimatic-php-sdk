
# Get Semesters Request

Get Semesters Request Model

## Structure

`GetSemestersRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `semesterIDs` | `?(int[])` | Optional | The requested semester IDs. | getSemesterIDs(): ?array | setSemesterIDs(?array semesterIDs): void |
| `startDate` | `?DateTime` | Optional | The start date for the range. All semesters that are on or after this day.<br>Default: **today’s date** | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The end date for the range. All semesters that are on or before this day.<br>Default: **StartDate** | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `active` | `?bool` | Optional | When true, the response only contains semesters which are activated. When false, only deactivated semesters are returned.<br>Default: **All semesters** | getActive(): ?bool | setActive(?bool active): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "SemesterIDs": [
    157
  ],
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "Active": false,
  "Limit": 220
}
```

