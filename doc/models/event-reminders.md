
# Event Reminders

Information about the event's reminders.

*This model accepts additional fields of type Object.*

## Structure

`EventReminders`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `UseDefault` | `Boolean` | Optional | Whether the default reminders of the calendar apply to the event. | Boolean getUseDefault() | setUseDefault(Boolean useDefault) |
| `Overrides` | [`List<Reminder>`](../../doc/models/reminder.md) | Optional | Overrides to apply instead of default reminders. Maximum 5 overrides.<br><br>**Constraints**: *Maximum Items*: `5` | List<Reminder> getOverrides() | setOverrides(List<Reminder> overrides) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "useDefault": false,
  "overrides": [
    {
      "method": "email",
      "minutes": 238,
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

