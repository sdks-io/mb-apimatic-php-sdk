
# Get Memberships Request

## Structure

`GetMembershipsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `membershipIds` | `?(int[])` | Optional | The requested membership IDs.<br /><br>Default: **all** IDs that the authenticated user’s access level allows. | getMembershipIds(): ?array | setMembershipIds(?array membershipIds): void |

## Example (as JSON)

```json
{
  "MembershipIds": [
    221
  ]
}
```

