
# Get Categories Request

Get Categories Request Model

## Structure

`GetCategoriesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryIds` | `?(int[])` | Optional | When included, the response only contains details about the specified category Ids. | getCategoryIds(): ?array | setCategoryIds(?array categoryIds): void |
| `subCategoryIds` | `?(int[])` | Optional | When included, the response only contains details about the specified subcategory Ids. | getSubCategoryIds(): ?array | setSubCategoryIds(?array subCategoryIds): void |
| `service` | `?bool` | Optional | When `true`, the response only contains details about Revenue Categories.<br>When `false`, only Product Revenue Categories are returned.<br>Default: **All Categories** | getService(): ?bool | setService(?bool service): void |
| `active` | `?bool` | Optional | When `true`, the response only contains categories which are activated.<br>When `false`, only deactivated categories are returned.<br>Default: **All Categories** | getActive(): ?bool | setActive(?bool active): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "CategoryIds": [
    189,
    190,
    191
  ],
  "SubCategoryIds": [
    120,
    121
  ],
  "Service": false,
  "Active": false,
  "Limit": 142
}
```

