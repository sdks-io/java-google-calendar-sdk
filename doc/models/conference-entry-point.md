
# Conference Entry Point

Information about an individual conference entry point.

*This model accepts additional fields of type Object.*

## Structure

`ConferenceEntryPoint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EntryPointType` | [`EntryPointType`](../../doc/models/entry-point-type.md) | Optional | The type of conference entry point. | EntryPointType getEntryPointType() | setEntryPointType(EntryPointType entryPointType) |
| `Uri` | `String` | Optional | The URI of the entry point. Maximum length is 1300 characters.<br><br>**Constraints**: *Maximum Length*: `1300` | String getUri() | setUri(String uri) |
| `Label` | `String` | Optional | The label for the URI. | String getLabel() | setLabel(String label) |
| `Pin` | `String` | Optional | The PIN to access the conference. | String getPin() | setPin(String pin) |
| `MeetingCode` | `String` | Optional | The meeting code to access the conference. | String getMeetingCode() | setMeetingCode(String meetingCode) |
| `Password` | `String` | Optional | The password to access the conference. | String getPassword() | setPassword(String password) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "uri": "https://example.com",
  "label": "Join via Google Meet",
  "pin": "123456",
  "meetingCode": "abc-defg-hij",
  "password": "abc-defg-hij",
  "entryPointType": "video",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

