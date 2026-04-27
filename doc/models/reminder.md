
# Reminder

A reminder for an event.

*This model accepts additional fields of type Object.*

## Structure

`Reminder`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Method` | [`ReminderMethod`](../../doc/models/reminder-method.md) | Required | The method used by a reminder. | ReminderMethod getMethod() | setMethod(ReminderMethod method) |
| `Minutes` | `int` | Required | Number of minutes before the start of the event when the reminder should trigger. Valid values are between 0 and 40320 (4 weeks).<br><br>**Constraints**: `>= 0`, `<= 40320` | int getMinutes() | setMinutes(int minutes) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "method": "email",
  "minutes": 30,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

