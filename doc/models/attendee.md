
# Attendee

An attendee of an event.

*This model accepts additional fields of type Object.*

## Structure

`Attendee`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | The attendee's Profile ID. | String getId() | setId(String id) |
| `Email` | `String` | Optional | The attendee's email address. Required when adding an attendee. | String getEmail() | setEmail(String email) |
| `DisplayName` | `String` | Optional | The attendee's name. | String getDisplayName() | setDisplayName(String displayName) |
| `Organizer` | `Boolean` | Optional | Whether the attendee is the organizer of the event. | Boolean getOrganizer() | setOrganizer(Boolean organizer) |
| `Self` | `Boolean` | Optional | Whether this entry represents the calendar on which this copy of the event appears. | Boolean getSelf() | setSelf(Boolean self) |
| `Resource` | `Boolean` | Optional | Whether the attendee is a resource (e.g. a room). | Boolean getResource() | setResource(Boolean resource) |
| `Optional` | `Boolean` | Optional | Whether this is an optional attendee.<br><br>**Default**: `false` | Boolean getOptional() | setOptional(Boolean optional) |
| `ResponseStatus` | [`ResponseStatus`](../../doc/models/response-status.md) | Optional | The attendee's response status. | ResponseStatus getResponseStatus() | setResponseStatus(ResponseStatus responseStatus) |
| `Comment` | `String` | Optional | The attendee's response comment. | String getComment() | setComment(String comment) |
| `AdditionalGuests` | `Integer` | Optional | Number of additional guests the attendee is bringing.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` | Integer getAdditionalGuests() | setAdditionalGuests(Integer additionalGuests) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "abc123",
  "email": "user@example.com",
  "displayName": "Google Meet",
  "organizer": false,
  "self": false,
  "resource": false,
  "optional": false,
  "comment": "Looking forward to it!",
  "additionalGuests": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

