
# Person

Identifies a person associated with the event, such as the creator or organizer.

*This model accepts additional fields of type Object.*

## Structure

`Person`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | The person's Profile ID. | String getId() | setId(String id) |
| `Email` | `String` | Optional | The person's email address. | String getEmail() | setEmail(String email) |
| `DisplayName` | `String` | Optional | The person's name. | String getDisplayName() | setDisplayName(String displayName) |
| `Self` | `Boolean` | Optional | Whether this person corresponds to the calendar owner. | Boolean getSelf() | setSelf(Boolean self) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "abc123",
  "email": "user@example.com",
  "displayName": "Google Meet",
  "self": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

