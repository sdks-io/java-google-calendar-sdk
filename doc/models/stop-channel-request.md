
# Stop Channel Request

Request body to stop a push notification channel. Requires the channel ID and resourceId returned from a previous watchEvents call.

*This model accepts additional fields of type Object.*

## Structure

`StopChannelRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | The UUID or unique string that identifies the channel, as provided when the channel was created. | String getId() | setId(String id) |
| `ResourceId` | `String` | Required | An opaque ID that identifies the resource being watched on this channel. Returned in the watchEvents response. | String getResourceId() | setResourceId(String resourceId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "01234567-89ab-cdef-0123-456789abcdef",
  "resourceId": "o3hgv1538sdjfh",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

