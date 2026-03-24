
# Get Genders Response

## Structure

`GetGendersResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `genderOptions` | [`?(GenderOption[])`](../../doc/models/gender-option.md) | Optional | A list of the gender options and their properties at the site | getGenderOptions(): ?array | setGenderOptions(?array genderOptions): void |

## Example (as JSON)

```json
{
  "GenderOptions": [
    {
      "Id": 118,
      "Name": "Name8",
      "IsActive": false,
      "IsDefault": false
    },
    {
      "Id": 118,
      "Name": "Name8",
      "IsActive": false,
      "IsDefault": false
    }
  ]
}
```

