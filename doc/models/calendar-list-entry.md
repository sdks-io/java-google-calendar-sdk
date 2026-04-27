
# Calendar List Entry

An entry on the user's calendar list.

*This model accepts additional fields of type Object.*

## Structure

`CalendarListEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Kind` | `String` | Optional | Type of the resource.<br><br>**Default**: `"calendar#calendarListEntry"` | String getKind() | setKind(String kind) |
| `Etag` | `String` | Optional | ETag of the resource. | String getEtag() | setEtag(String etag) |
| `Id` | `String` | Optional | Identifier of the calendar. Use this value as the calendarId path parameter in event operations. | String getId() | setId(String id) |
| `Summary` | `String` | Optional | Title of the calendar. | String getSummary() | setSummary(String summary) |
| `Description` | `String` | Optional | Description of the calendar. | String getDescription() | setDescription(String description) |
| `Location` | `String` | Optional | Geographic location of the calendar as free-form text. | String getLocation() | setLocation(String location) |
| `TimeZone` | `String` | Optional | The time zone of the calendar. | String getTimeZone() | setTimeZone(String timeZone) |
| `SummaryOverride` | `String` | Optional | The summary that the authenticated user has set for this calendar. | String getSummaryOverride() | setSummaryOverride(String summaryOverride) |
| `ColorId` | `String` | Optional | The color of the calendar. References an entry in the calendar section of the colors definition. | String getColorId() | setColorId(String colorId) |
| `BackgroundColor` | `String` | Optional | The main color of the calendar in hexadecimal format (e.g. "#0088aa"). | String getBackgroundColor() | setBackgroundColor(String backgroundColor) |
| `ForegroundColor` | `String` | Optional | The foreground color of the calendar in hexadecimal format (e.g. "#ffffff"). | String getForegroundColor() | setForegroundColor(String foregroundColor) |
| `Hidden` | `Boolean` | Optional | Whether the calendar has been hidden from the list.<br><br>**Default**: `false` | Boolean getHidden() | setHidden(Boolean hidden) |
| `Selected` | `Boolean` | Optional | Whether the calendar content shows up in the calendar UI.<br><br>**Default**: `false` | Boolean getSelected() | setSelected(Boolean selected) |
| `AccessRole` | [`CalendarAccessRole`](../../doc/models/calendar-access-role.md) | Optional | The user's access role for a calendar. | CalendarAccessRole getAccessRole() | setAccessRole(CalendarAccessRole accessRole) |
| `DefaultReminders` | [`List<Reminder>`](../../doc/models/reminder.md) | Optional | The default reminders that the authenticated user has for this calendar. | List<Reminder> getDefaultReminders() | setDefaultReminders(List<Reminder> defaultReminders) |
| `NotificationSettings` | [`CalendarListEntryNotificationSettings`](../../doc/models/calendar-list-entry-notification-settings.md) | Optional | The notifications the authenticated user receives for this calendar. | CalendarListEntryNotificationSettings getNotificationSettings() | setNotificationSettings(CalendarListEntryNotificationSettings notificationSettings) |
| `Primary` | `Boolean` | Optional | Whether the calendar is the primary calendar of the authenticated user. | Boolean getPrimary() | setPrimary(Boolean primary) |
| `Deleted` | `Boolean` | Optional | Whether the calendar list entry has been removed from the list.<br><br>**Default**: `false` | Boolean getDeleted() | setDeleted(Boolean deleted) |
| `ConferenceProperties` | [`CalendarListEntryConferenceProperties`](../../doc/models/calendar-list-entry-conference-properties.md) | Optional | Conference properties for this calendar. | CalendarListEntryConferenceProperties getConferenceProperties() | setConferenceProperties(CalendarListEntryConferenceProperties conferenceProperties) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "kind": "calendar#calendarListEntry",
  "etag": "\"etag_value\"",
  "id": "user@example.com",
  "summary": "Work Calendar",
  "description": "Shared calendar for the product team.",
  "location": "123 Main St, City",
  "timeZone": "America/New_York",
  "summaryOverride": "My Work Calendar",
  "colorId": "1",
  "backgroundColor": "#0088aa",
  "foregroundColor": "#ffffff",
  "hidden": false,
  "selected": false,
  "primary": false,
  "deleted": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

