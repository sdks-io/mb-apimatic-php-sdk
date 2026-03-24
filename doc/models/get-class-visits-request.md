
# Get Class Visits Request

Get class visit request.

## Structure

`GetClassVisitsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `classID` | `int` | Required | The class ID. | getClassID(): int | setClassID(int classID): void |
| `lastModifiedDate` | `?DateTime` | Optional | When included in the request, only records modified on or after the `LastModifiedDate` specified are included in the response. | getLastModifiedDate(): ?\DateTime | setLastModifiedDate(?\DateTime lastModifiedDate): void |
| `useSiteSettingsStaffName` | `?bool` | Optional | When `true`, the staff DisplayName will be populated based on site-level settings.<br>When `false` or omitted, the staff DisplayName will contain only the FirstName. | getUseSiteSettingsStaffName(): ?bool | setUseSiteSettingsStaffName(?bool useSiteSettingsStaffName): void |

## Example (as JSON)

```json
{
  "ClassID": 200,
  "LastModifiedDate": "2016-03-13T12:52:32.123Z",
  "UseSiteSettingsStaffName": false
}
```

