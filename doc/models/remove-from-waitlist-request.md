
# Remove from Waitlist Request

## Structure

`RemoveFromWaitlistRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `waitlistEntryIds` | `int[]` | Required | A list of `WaitlistEntryIds` to remove from the waiting list. | getWaitlistEntryIds(): array | setWaitlistEntryIds(array waitlistEntryIds): void |

## Example (as JSON)

```json
{
  "WaitlistEntryIds": [
    237,
    238
  ]
}
```

