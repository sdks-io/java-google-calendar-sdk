
# Conference Data

Information about a conference (e.g. Google Meet).

*This model accepts additional fields of type Object.*

## Structure

`ConferenceData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CreateRequest` | [`ConferenceCreateRequest`](../../doc/models/conference-create-request.md) | Optional | A request to generate a new conference and attach it to the event. | ConferenceCreateRequest getCreateRequest() | setCreateRequest(ConferenceCreateRequest createRequest) |
| `EntryPoints` | [`List<ConferenceEntryPoint>`](../../doc/models/conference-entry-point.md) | Optional | Information about individual conference entry points. | List<ConferenceEntryPoint> getEntryPoints() | setEntryPoints(List<ConferenceEntryPoint> entryPoints) |
| `ConferenceSolution` | [`ConferenceSolution`](../../doc/models/conference-solution.md) | Optional | Conference solution information, such as Google Meet. | ConferenceSolution getConferenceSolution() | setConferenceSolution(ConferenceSolution conferenceSolution) |
| `ConferenceId` | `String` | Optional | The ID of the conference. | String getConferenceId() | setConferenceId(String conferenceId) |
| `Notes` | `String` | Optional | Additional notes to display to the user. May contain HTML. | String getNotes() | setNotes(String notes) |
| `Signature` | `String` | Optional | Server-generated signature of the conference data. | String getSignature() | setSignature(String signature) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "conferenceId": "abc123",
  "notes": "Join via Google Meet",
  "signature": "ADqupKAXQVTm0QAAAAG1WGkfpA==",
  "createRequest": {
    "requestId": "requestId2",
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
  },
  "entryPoints": [
    {
      "entryPointType": "sip",
      "uri": "uri2",
      "label": "label8",
      "pin": "pin6",
      "meetingCode": "meetingCode6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "entryPointType": "sip",
      "uri": "uri2",
      "label": "label8",
      "pin": "pin6",
      "meetingCode": "meetingCode6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "conferenceSolution": {
    "key": {
      "type": "type0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "name": "name4",
    "iconUri": "iconUri6",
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

