
# Event List

A paginated list of events on a calendar.

*This model accepts additional fields of type Object.*

## Structure

`EventList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Kind` | `String` | Optional | Type of the collection.<br><br>**Default**: `"calendar#events"` | String getKind() | setKind(String kind) |
| `Etag` | `String` | Optional | ETag of the collection. | String getEtag() | setEtag(String etag) |
| `Summary` | `String` | Optional | Title of the calendar. | String getSummary() | setSummary(String summary) |
| `Description` | `String` | Optional | Description of the calendar. | String getDescription() | setDescription(String description) |
| `Updated` | `LocalDateTime` | Optional | Last modification time of the calendar (RFC3339). | LocalDateTime getUpdated() | setUpdated(LocalDateTime updated) |
| `TimeZone` | `String` | Optional | The time zone of the calendar. | String getTimeZone() | setTimeZone(String timeZone) |
| `AccessRole` | [`CalendarAccessRole`](../../doc/models/calendar-access-role.md) | Optional | The user's access role for a calendar. | CalendarAccessRole getAccessRole() | setAccessRole(CalendarAccessRole accessRole) |
| `DefaultReminders` | [`List<Reminder>`](../../doc/models/reminder.md) | Optional | Default reminders on the calendar for the authenticated user. | List<Reminder> getDefaultReminders() | setDefaultReminders(List<Reminder> defaultReminders) |
| `NextPageToken` | `String` | Optional | Token used to access the next page of this result. Omitted if no further results are available. | String getNextPageToken() | setNextPageToken(String nextPageToken) |
| `NextSyncToken` | `String` | Optional | Token used for incremental synchronization at a later point. Only provided on the last page of results. | String getNextSyncToken() | setNextSyncToken(String nextSyncToken) |
| `Items` | [`List<Event>`](../../doc/models/event.md) | Optional | List of events on the calendar. | List<Event> getItems() | setItems(List<Event> items) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "kind": "calendar#events",
  "etag": "\"etag_value\"",
  "summary": "Work Calendar",
  "description": "Shared calendar for the product team.",
  "updated": "01/15/2024 09:00:00",
  "timeZone": "America/New_York",
  "nextPageToken": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA",
  "nextSyncToken": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

