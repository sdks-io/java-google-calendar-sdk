
# Calendar List Entry Conference Properties

Conference properties for this calendar.

*This model accepts additional fields of type Object.*

## Structure

`CalendarListEntryConferenceProperties`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AllowedConferenceSolutionTypes` | [`List<ConferenceSolutionType>`](../../doc/models/conference-solution-type.md) | Optional | The types of conference solutions supported for this calendar. | List<ConferenceSolutionType> getAllowedConferenceSolutionTypes() | setAllowedConferenceSolutionTypes(List<ConferenceSolutionType> allowedConferenceSolutionTypes) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "allowedConferenceSolutionTypes": [
    "eventNamedHangout",
    "hangoutsMeet"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

