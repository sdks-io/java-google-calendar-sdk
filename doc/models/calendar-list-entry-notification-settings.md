
# Calendar List Entry Notification Settings

The notifications the authenticated user receives for this calendar.

*This model accepts additional fields of type Object.*

## Structure

`CalendarListEntryNotificationSettings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Notifications` | [`List<CalendarNotification>`](../../doc/models/calendar-notification.md) | Optional | List of notification settings for this calendar. | List<CalendarNotification> getNotifications() | setNotifications(List<CalendarNotification> notifications) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "notifications": [
    {
      "type": "eventCancellation",
      "method": "email",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "eventCancellation",
      "method": "email",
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

