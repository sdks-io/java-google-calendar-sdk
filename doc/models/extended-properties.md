
# Extended Properties

Extended properties of the event.

*This model accepts additional fields of type Object.*

## Structure

`ExtendedProperties`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Private` | `Map<String, String>` | Optional | Properties that are private to the copy of the event that appears on this calendar. | Map<String, String> getPrivate() | setPrivate(Map<String, String> mPrivate) |
| `Shared` | `Map<String, String>` | Optional | Properties that are shared between copies of the event on other attendees' calendars. | Map<String, String> getShared() | setShared(Map<String, String> shared) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "private": {
    "key0": "private0",
    "key1": "private1"
  },
  "shared": {
    "key0": "shared0",
    "key1": "shared9",
    "key2": "shared8"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

