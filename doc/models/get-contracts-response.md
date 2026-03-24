
# Get Contracts Response

## Structure

`GetContractsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paginationResponse` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | Contains information about the pagination to use. | getPaginationResponse(): ?PaginationResponse | setPaginationResponse(?PaginationResponse paginationResponse): void |
| `contracts` | [`?(Contract[])`](../../doc/models/contract.md) | Optional | Contains information about each contract. | getContracts(): ?array | setContracts(?array contracts): void |

## Example (as JSON)

```json
{
  "PaginationResponse": {
    "RequestedLimit": 22,
    "RequestedOffset": 0,
    "PageSize": 172,
    "TotalResults": 112
  },
  "Contracts": [
    {
      "Id": 44,
      "Name": "Name6",
      "Description": "Description0",
      "AssignsMembershipId": 176,
      "AssignsMembershipName": "AssignsMembershipName4"
    }
  ]
}
```

