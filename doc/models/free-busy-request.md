
# Free Busy Request

Request body for querying free/busy information.

*This model accepts additional fields of type Object.*

## Structure

`FreeBusyRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TimeMin` | `LocalDateTime` | Required | The start of the interval for the query (RFC3339). | LocalDateTime getTimeMin() | setTimeMin(LocalDateTime timeMin) |
| `TimeMax` | `LocalDateTime` | Required | The end of the interval for the query (RFC3339). | LocalDateTime getTimeMax() | setTimeMax(LocalDateTime timeMax) |
| `TimeZone` | `String` | Optional | Time zone used in the response. Optional. Defaults to UTC. | String getTimeZone() | setTimeZone(String timeZone) |
| `GroupExpansionMax` | `Integer` | Optional | Maximal number of calendar identifiers to be provided for a single group. Maximum value is 100.<br><br>**Constraints**: `>= 1`, `<= 100` | Integer getGroupExpansionMax() | setGroupExpansionMax(Integer groupExpansionMax) |
| `CalendarExpansionMax` | `Integer` | Optional | Maximal number of calendars whose free/busy information is to be returned. Maximum value is 50.<br><br>**Constraints**: `>= 1`, `<= 50` | Integer getCalendarExpansionMax() | setCalendarExpansionMax(Integer calendarExpansionMax) |
| `Items` | [`List<FreeBusyRequestItem>`](../../doc/models/free-busy-request-item.md) | Required | List of calendars and/or groups to query. | List<FreeBusyRequestItem> getItems() | setItems(List<FreeBusyRequestItem> items) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "timeMin": "01/15/2024 09:00:00",
  "timeMax": "01/15/2024 09:00:00",
  "timeZone": "America/New_York",
  "groupExpansionMax": 50,
  "calendarExpansionMax": 25,
  "items": [
    {
      "id": "primary",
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

