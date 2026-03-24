
# Product

Represents a product.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `productId` | `?int` | Optional | The unique ID associated with product. | getProductId(): ?int | setProductId(?int productId): void |
| `id` | `?string` | Optional | The barcode number of the product. This is the `PurchasedItems[].BarcodeId` returned from GET Sales. | getId(): ?string | setId(?string id): void |
| `categoryId` | `?int` | Optional | The revenue category ID of the product. Use this ID when calling the GET Categories endpoint. | getCategoryId(): ?int | setCategoryId(?int categoryId): void |
| `subCategoryId` | `?int` | Optional | The SubCategory ID of the product. Use this ID when calling the GET Categories endpoint. | getSubCategoryId(): ?int | setSubCategoryId(?int subCategoryId): void |
| `secondaryCategoryId` | `?int` | Optional | The SecondaryCategory ID of the product. Use this ID when calling the GET Categories endpoint. | getSecondaryCategoryId(): ?int | setSecondaryCategoryId(?int secondaryCategoryId): void |
| `price` | `?float` | Optional | The price of the product. | getPrice(): ?float | setPrice(?float price): void |
| `taxIncluded` | `?float` | Optional | If tax inclusive-pricing is enabled, this field shows how much tax was added to the price. To fetch this value `LocationId` must be passed as a query parameter. | getTaxIncluded(): ?float | setTaxIncluded(?float taxIncluded): void |
| `taxRate` | `?float` | Optional | The tax rate that was applied to this purchase. To fetch this value `LocationId` must be passed as a query parameter. | getTaxRate(): ?float | setTaxRate(?float taxRate): void |
| `groupId` | `?int` | Optional | The unique ID of the product group. | getGroupId(): ?int | setGroupId(?int groupId): void |
| `name` | `?string` | Optional | The name of the product. | getName(): ?string | setName(?string name): void |
| `onlinePrice` | `?float` | Optional | The online price of the product. | getOnlinePrice(): ?float | setOnlinePrice(?float onlinePrice): void |
| `shortDescription` | `?string` | Optional | A short text description of the product. | getShortDescription(): ?string | setShortDescription(?string shortDescription): void |
| `longDescription` | `?string` | Optional | A long, more detailed text description of the product. | getLongDescription(): ?string | setLongDescription(?string longDescription): void |
| `typeGroup` | `?int` | Optional | The Type group of the product. | getTypeGroup(): ?int | setTypeGroup(?int typeGroup): void |
| `supplierId` | `?int` | Optional | The unique ID of the supplier of product. | getSupplierId(): ?int | setSupplierId(?int supplierId): void |
| `supplierName` | `?string` | Optional | The Supplier Name of the product. | getSupplierName(): ?string | setSupplierName(?string supplierName): void |
| `imageURL` | `?string` | Optional | The URL of the image associated with this product. | getImageURL(): ?string | setImageURL(?string imageURL): void |
| `color` | [`?Color`](../../doc/models/color.md) | Optional | A color used by products. | getColor(): ?Color | setColor(?Color color): void |
| `size` | [`?Size`](../../doc/models/size.md) | Optional | - | getSize(): ?Size | setSize(?Size size): void |
| `manufacturerId` | `?string` | Optional | The ID number attributed to the product by the manufacturer. | getManufacturerId(): ?string | setManufacturerId(?string manufacturerId): void |

## Example (as JSON)

```json
{
  "ProductId": 172,
  "Id": "Id0",
  "CategoryId": 128,
  "SubCategoryId": 164,
  "SecondaryCategoryId": 118
}
```

