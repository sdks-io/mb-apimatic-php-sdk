
# Update Staff Permissions Response

## Structure

`UpdateStaffPermissionsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `userGroup` | [`?StaffPermissionGroup`](../../doc/models/staff-permission-group.md) | Optional | - | getUserGroup(): ?StaffPermissionGroup | setUserGroup(?StaffPermissionGroup userGroup): void |

## Example (as JSON)

```json
{
  "UserGroup": {
    "PermissionGroupName": "PermissionGroupName8",
    "IpRestricted": false,
    "AllowedPermissions": [
      "ViewAppointmentSchedule",
      "ManageClassNotes"
    ],
    "DeniedPermissions": [
      "CashDrawerReportAnyDate",
      "DailyCloseoutReport"
    ]
  }
}
```

