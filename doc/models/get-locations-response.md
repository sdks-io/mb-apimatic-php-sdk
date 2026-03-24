
# Get Locations Response

## Structure

`GetLocationsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paginationResponse` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | Contains information about the pagination to use. | getPaginationResponse(): ?PaginationResponse | setPaginationResponse(?PaginationResponse paginationResponse): void |
| `locations` | [`?(Location[])`](../../doc/models/location.md) | Optional | Contains information about the locations. | getLocations(): ?array | setLocations(?array locations): void |

## Example (as JSON)

```json
{
  "PaginationResponse": {
    "RequestedLimit": 22,
    "RequestedOffset": 0,
    "PageSize": 172,
    "TotalResults": 112
  },
  "Locations": [
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs2"
      ],
      "Address": "Address6",
      "Address2": "Address28",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription2"
    },
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs2"
      ],
      "Address": "Address6",
      "Address2": "Address28",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription2"
    },
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs2"
      ],
      "Address": "Address6",
      "Address2": "Address28",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription2"
    }
  ]
}
```

