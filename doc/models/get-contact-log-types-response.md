
# Get Contact Log Types Response

## Structure

`GetContactLogTypesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paginationResponse` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | Contains information about the pagination to use. | getPaginationResponse(): ?PaginationResponse | setPaginationResponse(?PaginationResponse paginationResponse): void |
| `contactLogTypes` | [`?(ContactLogType[])`](../../doc/models/contact-log-type.md) | Optional | The requested Active ContactLogTypes | getContactLogTypes(): ?array | setContactLogTypes(?array contactLogTypes): void |

## Example (as JSON)

```json
{
  "PaginationResponse": {
    "RequestedLimit": 22,
    "RequestedOffset": 0,
    "PageSize": 172,
    "TotalResults": 112
  },
  "ContactLogTypes": [
    {
      "Id": 34,
      "Name": "Name0",
      "SubTypes": [
        {
          "Id": 102,
          "Name": "Name6"
        },
        {
          "Id": 102,
          "Name": "Name6"
        },
        {
          "Id": 102,
          "Name": "Name6"
        }
      ]
    },
    {
      "Id": 34,
      "Name": "Name0",
      "SubTypes": [
        {
          "Id": 102,
          "Name": "Name6"
        },
        {
          "Id": 102,
          "Name": "Name6"
        },
        {
          "Id": 102,
          "Name": "Name6"
        }
      ]
    },
    {
      "Id": 34,
      "Name": "Name0",
      "SubTypes": [
        {
          "Id": 102,
          "Name": "Name6"
        },
        {
          "Id": 102,
          "Name": "Name6"
        },
        {
          "Id": 102,
          "Name": "Name6"
        }
      ]
    }
  ]
}
```

