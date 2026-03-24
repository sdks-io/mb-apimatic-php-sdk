
# Upload Client Photo Request

## Structure

`UploadClientPhotoRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `bytes` | `string` | Required | A Base64-encoded string representation of the image’s byte array. | getBytes(): string | setBytes(string bytes): void |
| `clientId` | `string` | Required | The RSSID of the client for whom the photo is to be uploaded. | getClientId(): string | setClientId(string clientId): void |

## Example (as JSON)

```json
{
  "Bytes": "Bytes4",
  "ClientId": "ClientId8"
}
```

