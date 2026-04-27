
# Free Busy Error

An error associated with a free/busy calendar or group query.

*This model accepts additional fields of type Object.*

## Structure

`FreeBusyError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Domain` | `String` | Optional | The error domain. | String getDomain() | setDomain(String domain) |
| `Reason` | `String` | Optional | The error reason code. | String getReason() | setReason(String reason) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "domain": "calendar",
  "reason": "notFound",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

