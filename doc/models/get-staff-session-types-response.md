
# Get Staff Session Types Response

## Structure

`GetStaffSessionTypesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paginationResponse` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | Contains information about the pagination to use. | getPaginationResponse(): ?PaginationResponse | setPaginationResponse(?PaginationResponse paginationResponse): void |
| `staffSessionTypes` | [`?(StaffSessionType[])`](../../doc/models/staff-session-type.md) | Optional | Contains information about staff member session types. | getStaffSessionTypes(): ?array | setStaffSessionTypes(?array staffSessionTypes): void |

## Example (as JSON)

```json
{
  "PaginationResponse": {
    "RequestedLimit": 22,
    "RequestedOffset": 0,
    "PageSize": 172,
    "TotalResults": 112
  },
  "StaffSessionTypes": [
    {
      "StaffId": 44,
      "Type": "Enrollment",
      "Id": 34,
      "Name": "Name6",
      "NumDeducted": 82
    },
    {
      "StaffId": 44,
      "Type": "Enrollment",
      "Id": 34,
      "Name": "Name6",
      "NumDeducted": 82
    },
    {
      "StaffId": 44,
      "Type": "Enrollment",
      "Id": 34,
      "Name": "Name6",
      "NumDeducted": 82
    }
  ]
}
```

