
# Channel Params

Additional parameters controlling delivery channel behavior.

*This model accepts additional fields of type Object.*

## Structure

`ChannelParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ttl` | `String` | Optional | The time-to-live in seconds for the notification channel. Default is 604800 (1 week). | String getTtl() | setTtl(String ttl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "ttl": "604800",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

