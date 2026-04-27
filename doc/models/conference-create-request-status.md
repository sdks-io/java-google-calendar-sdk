
# Conference Create Request Status

Status of the conference create request.

*This model accepts additional fields of type Object.*

## Structure

`ConferenceCreateRequestStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | [`ConferenceRequestStatusCode`](../../doc/models/conference-request-status-code.md) | Optional | Status of the conference create request. | ConferenceRequestStatusCode getStatusCode() | setStatusCode(ConferenceRequestStatusCode statusCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "statusCode": "pending",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

