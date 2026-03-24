
# Get Packages Request

## Structure

`GetPackagesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `packageIds` | `?(int[])` | Optional | A list of the packages IDs to filter by. | getPackageIds(): ?array | setPackageIds(?array packageIds): void |
| `sellOnline` | `?bool` | Optional | When `true`, only returns products that can be sold online.<br /><br>When `false`, all products are returned.<br /><br>Default: **false** | getSellOnline(): ?bool | setSellOnline(?bool sellOnline): void |
| `locationId` | `?int` | Optional | The location ID to use to determine the tax for the products that this request returns.<br /><br>Default: **online store** | getLocationId(): ?int | setLocationId(?int locationId): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "PackageIds": [
    255,
    0,
    1
  ],
  "SellOnline": false,
  "LocationId": 226,
  "Limit": 20,
  "Offset": 210
}
```

