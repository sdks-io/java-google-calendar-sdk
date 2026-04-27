
# Conference Create Request

A request to generate a new conference and attach it to the event.

*This model accepts additional fields of type Object.*

## Structure

`ConferenceCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RequestId` | `String` | Optional | Unique client-generated ID for this request. Clients should regenerate this ID for every new request. | String getRequestId() | setRequestId(String requestId) |
| `ConferenceSolutionKey` | [`ConferenceSolutionKey`](../../doc/models/conference-solution-key.md) | Optional | Identifies a conference solution type. | ConferenceSolutionKey getConferenceSolutionKey() | setConferenceSolutionKey(ConferenceSolutionKey conferenceSolutionKey) |
| `Status` | [`ConferenceCreateRequestStatus`](../../doc/models/conference-create-request-status.md) | Optional | Status of the conference create request. | ConferenceCreateRequestStatus getStatus() | setStatus(ConferenceCreateRequestStatus status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "requestId": "req-7br2q3k68p36c",
  "conferenceSolutionKey": {
    "type": "type6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "status": {
    "statusCode": "success",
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

