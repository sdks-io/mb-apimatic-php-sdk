
# Upload Client Document Request

## Structure

`UploadClientDocumentRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `string` | Required | The RSSID of the client for whom the document is to be uploaded. | getClientId(): string | setClientId(string clientId): void |
| `file` | [`ClientDocument`](../../doc/models/client-document.md) | Required | - | getFile(): ClientDocument | setFile(ClientDocument file): void |

## Example (as JSON)

```json
{
  "ClientId": "ClientId6",
  "File": {
    "FileName": "FileName6",
    "MediaType": "MediaType6",
    "Buffer": "Buffer8"
  }
}
```

