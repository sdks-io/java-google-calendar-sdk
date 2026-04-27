
# Calendar List Response

A paginated list of the user's calendar list entries.

*This model accepts additional fields of type Object.*

## Structure

`CalendarListResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Kind` | `String` | Optional | Type of the collection.<br><br>**Default**: `"calendar#calendarList"` | String getKind() | setKind(String kind) |
| `Etag` | `String` | Optional | ETag of the collection. | String getEtag() | setEtag(String etag) |
| `NextPageToken` | `String` | Optional | Token used to access the next page of this result. Omitted if no further results are available. | String getNextPageToken() | setNextPageToken(String nextPageToken) |
| `NextSyncToken` | `String` | Optional | Token used for incremental synchronization at a later point. Only provided on the last page of results. | String getNextSyncToken() | setNextSyncToken(String nextSyncToken) |
| `Items` | [`List<CalendarListEntry>`](../../doc/models/calendar-list-entry.md) | Optional | Calendars on the user's calendar list. | List<CalendarListEntry> getItems() | setItems(List<CalendarListEntry> items) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "kind": "calendar#calendarList",
  "etag": "\"etag_value\"",
  "nextPageToken": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA",
  "nextSyncToken": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA",
  "items": [
    {
      "kind": "kind6",
      "etag": "etag4",
      "id": "id8",
      "summary": "summary0",
      "description": "description2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "kind": "kind6",
      "etag": "etag4",
      "id": "id8",
      "summary": "summary0",
      "description": "description2",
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

