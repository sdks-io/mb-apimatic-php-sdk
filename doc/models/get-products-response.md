
# Get Products Response

Represents the response object for retrieving products.

## Structure

`GetProductsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paginationResponse` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | Contains information about the pagination to use. | getPaginationResponse(): ?PaginationResponse | setPaginationResponse(?PaginationResponse paginationResponse): void |
| `products` | [`?(Product[])`](../../doc/models/product.md) | Optional | Contains information about the products. | getProducts(): ?array | setProducts(?array products): void |

## Example (as JSON)

```json
{
  "PaginationResponse": {
    "RequestedLimit": 22,
    "RequestedOffset": 0,
    "PageSize": 172,
    "TotalResults": 112
  },
  "Products": [
    {
      "ProductId": 92,
      "Id": "Id0",
      "CategoryId": 48,
      "SubCategoryId": 84,
      "SecondaryCategoryId": 38
    },
    {
      "ProductId": 92,
      "Id": "Id0",
      "CategoryId": 48,
      "SubCategoryId": 84,
      "SecondaryCategoryId": 38
    },
    {
      "ProductId": 92,
      "Id": "Id0",
      "CategoryId": 48,
      "SubCategoryId": 84,
      "SecondaryCategoryId": 38
    }
  ]
}
```

