
# Watch Request

Request body to set up a push notification channel.

*This model accepts additional fields of type Object.*

## Structure

`WatchRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | A UUID or similar unique string that identifies this channel. | String getId() | setId(String id) |
| `Token` | `String` | Optional | An arbitrary string delivered to the target address with each notification. Optional. | String getToken() | setToken(String token) |
| `Type` | [`ChannelType`](../../doc/models/channel-type.md) | Required | The type of delivery mechanism used for the notification channel. | ChannelType getType() | setType(ChannelType type) |
| `Address` | `String` | Required | The address where notifications are delivered for this channel. Must be HTTPS. | String getAddress() | setAddress(String address) |
| `Params` | [`ChannelParams`](../../doc/models/channel-params.md) | Optional | Additional parameters controlling delivery channel behavior. | ChannelParams getParams() | setParams(ChannelParams params) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "01234567-89ab-cdef-0123-456789abcdef",
  "token": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA",
  "type": "web_hook",
  "address": "https://example.com",
  "params": {
    "ttl": "ttl6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

