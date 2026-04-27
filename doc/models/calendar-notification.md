
# Calendar Notification

A notification setting for a calendar.

*This model accepts additional fields of type Object.*

## Structure

`CalendarNotification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`CalendarNotificationType`](../../doc/models/calendar-notification-type.md) | Optional | The type of notification. | CalendarNotificationType getType() | setType(CalendarNotificationType type) |
| `Method` | [`CalendarNotificationMethod`](../../doc/models/calendar-notification-method.md) | Optional | The method used to deliver the notification. Currently only "email" is supported. | CalendarNotificationMethod getMethod() | setMethod(CalendarNotificationMethod method) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "agenda",
  "method": "email",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

