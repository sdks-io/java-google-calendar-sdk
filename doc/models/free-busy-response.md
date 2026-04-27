
# Free Busy Response

Response with free/busy information.

*This model accepts additional fields of type Object.*

## Structure

`FreeBusyResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Kind` | `String` | Optional | Type of the resource.<br><br>**Default**: `"calendar#freeBusy"` | String getKind() | setKind(String kind) |
| `TimeMin` | `LocalDateTime` | Optional | The start of the time range queried. | LocalDateTime getTimeMin() | setTimeMin(LocalDateTime timeMin) |
| `TimeMax` | `LocalDateTime` | Optional | The end of the time range queried. | LocalDateTime getTimeMax() | setTimeMax(LocalDateTime timeMax) |
| `Calendars` | [`Map<String, FreeBusyCalendar>`](../../doc/models/free-busy-calendar.md) | Optional | Free/busy information for each requested calendar. | Map<String, FreeBusyCalendar> getCalendars() | setCalendars(Map<String, FreeBusyCalendar> calendars) |
| `Groups` | [`Map<String, FreeBusyGroup>`](../../doc/models/free-busy-group.md) | Optional | Expansion of groups. | Map<String, FreeBusyGroup> getGroups() | setGroups(Map<String, FreeBusyGroup> groups) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "kind": "calendar#freeBusy",
  "timeMin": "01/15/2024 09:00:00",
  "timeMax": "01/15/2024 09:00:00",
  "calendars": {
    "key0": {
      "busy": [
        {
          "start": "2016-03-13T12:52:32.123Z",
          "end": "2016-03-13T12:52:32.123Z",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "errors": [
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
    },
    "key1": {
      "busy": [
        {
          "start": "2016-03-13T12:52:32.123Z",
          "end": "2016-03-13T12:52:32.123Z",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "errors": [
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
    },
    "key2": {
      "busy": [
        {
          "start": "2016-03-13T12:52:32.123Z",
          "end": "2016-03-13T12:52:32.123Z",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "errors": [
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
  },
  "groups": {
    "key0": {
      "calendars": [
        "calendars5"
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
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

