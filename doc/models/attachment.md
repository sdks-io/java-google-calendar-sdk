
# Attachment

A file attachment for an event.

*This model accepts additional fields of type Object.*

## Structure

`Attachment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FileUrl` | `String` | Optional | URL link to the attachment. Required when adding an attachment. | String getFileUrl() | setFileUrl(String fileUrl) |
| `Title` | `String` | Optional | Attachment title. | String getTitle() | setTitle(String title) |
| `MimeType` | `String` | Optional | Internet media type (MIME type) of the attachment. | String getMimeType() | setMimeType(String mimeType) |
| `IconLink` | `String` | Optional | URL link to the attachment's icon. | String getIconLink() | setIconLink(String iconLink) |
| `FileId` | `String` | Optional | ID of the attached file. Only populated for Google Drive files. | String getFileId() | setFileId(String fileId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "fileUrl": "https://example.com",
  "title": "Q4 Planning Document",
  "mimeType": "application/pdf",
  "iconLink": "https://example.com",
  "fileId": "abc123",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

