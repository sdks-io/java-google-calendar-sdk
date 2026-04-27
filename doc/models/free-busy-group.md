
# Free Busy Group

Expansion result for a single group.

*This model accepts additional fields of type Object.*

## Structure

`FreeBusyGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Calendars` | `List<String>` | Optional | List of calendars that are members of this group. | List<String> getCalendars() | setCalendars(List<String> calendars) |
| `Errors` | [`List<FreeBusyError>`](../../doc/models/free-busy-error.md) | Optional | Optional errors for this group. | List<FreeBusyError> getErrors() | setErrors(List<FreeBusyError> errors) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "calendars": [
    "calendars1",
    "calendars2"
  ],
  "errors": [
    {
      "domain": "domain6",
      "reason": "reason4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "domain": "domain6",
      "reason": "reason4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "domain": "domain6",
      "reason": "reason4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

