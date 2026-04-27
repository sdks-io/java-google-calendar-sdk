
# Channel

A notification channel used to watch for resource changes.

*This model accepts additional fields of type Object.*

## Structure

`Channel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Kind` | `String` | Optional | Identifies this as a notification channel used to watch for changes to a resource.<br><br>**Default**: `"api#channel"` | String getKind() | setKind(String kind) |
| `Id` | `String` | Optional | A UUID or similar unique string that identifies this channel. | String getId() | setId(String id) |
| `ResourceId` | `String` | Optional | An opaque value that identifies the resource being watched on this channel. | String getResourceId() | setResourceId(String resourceId) |
| `ResourceUri` | `String` | Optional | A version-specific identifier for the watched resource. | String getResourceUri() | setResourceUri(String resourceUri) |
| `Token` | `String` | Optional | An arbitrary string delivered to the target address with each notification. | String getToken() | setToken(String token) |
| `Expiration` | `Long` | Optional | Date and time of notification channel expiration, expressed as a Unix timestamp, in milliseconds. | Long getExpiration() | setExpiration(Long expiration) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "kind": "api#channel",
  "id": "01234567-89ab-cdef-0123-456789abcdef",
  "resourceId": "o3hgv1538sdjfh",
  "resourceUri": "https://example.com",
  "token": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA",
  "expiration": 1735689600000,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

