
# Error Response Error Errors Items

ErrorResponseErrorErrorsItems object.

*This model accepts additional fields of type Object.*

## Structure

`ErrorResponseErrorErrorsItems`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Domain` | `String` | Optional | The error domain. | String getDomain() | setDomain(String domain) |
| `Reason` | `String` | Optional | The error reason code. | String getReason() | setReason(String reason) |
| `Message` | `String` | Optional | A human-readable error message. | String getMessage() | setMessage(String message) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "domain": "calendar",
  "reason": "notFound",
  "message": "Resource not found.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

