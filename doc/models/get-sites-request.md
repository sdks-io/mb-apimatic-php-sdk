
# Get Sites Request

## Structure

`GetSitesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `siteIds` | `?(int[])` | Optional | List of the requested site IDs. When omitted, returns all sites that the source has access to. | getSiteIds(): ?array | setSiteIds(?array siteIds): void |
| `includeLeadChannels` | `?bool` | Optional | This is an optional parameter to get lead channels for a Site. | getIncludeLeadChannels(): ?bool | setIncludeLeadChannels(?bool includeLeadChannels): void |
| `includePerStaffPricing` | `?bool` | Optional | Include whether or not studios have per staff pricing enabled. | getIncludePerStaffPricing(): ?bool | setIncludePerStaffPricing(?bool includePerStaffPricing): void |
| `limit` | `?int` | Optional | Number of results to include, defaults to 100 | getLimit(): ?int | setLimit(?int limit): void |
| `offset` | `?int` | Optional | Page offset, defaults to 0. | getOffset(): ?int | setOffset(?int offset): void |

## Example (as JSON)

```json
{
  "SiteIds": [
    251,
    252,
    253
  ],
  "IncludeLeadChannels": false,
  "IncludePerStaffPricing": false,
  "Limit": 26,
  "Offset": 92
}
```

