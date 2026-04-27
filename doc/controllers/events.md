# Events

Operations on calendar events.

```java
EventsApi eventsApi = client.getEventsApi();
```

## Class Name

`EventsApi`

## Methods

* [List Events](../../doc/controllers/events.md#list-events)
* [Create Event](../../doc/controllers/events.md#create-event)
* [Patch Event](../../doc/controllers/events.md#patch-event)
* [Delete Event](../../doc/controllers/events.md#delete-event)
* [Watch Events](../../doc/controllers/events.md#watch-events)


# List Events

Returns events on the specified calendar. Results are paginated and ordered by start time (when singleEvents is true) or by last modification time (default).

```java
CompletableFuture<ApiResponse<EventList>> listEventsAsync(
    final String calendarId,
    final List<EventType> eventTypes,
    final String iCalUid,
    final Integer maxAttendees,
    final Integer maxResults,
    final EventOrderBy orderBy,
    final String pageToken,
    final String privateExtendedProperty,
    final String q,
    final String sharedExtendedProperty,
    final Boolean showDeleted,
    final Boolean showHiddenInvitations,
    final Boolean singleEvents,
    final String syncToken,
    final LocalDateTime timeMax,
    final LocalDateTime timeMin,
    final String timeZone,
    final LocalDateTime updatedMin)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendarId` | `String` | Template, Required | Calendar identifier. To retrieve calendar IDs call the calendarList.list method. Use the keyword "primary" to access the primary calendar of the currently logged-in user. |
| `eventTypes` | [`List<EventType>`](../../doc/models/event-type.md) | Query, Optional | Filter by event type. May be repeated to include multiple types. |
| `iCalUid` | `String` | Query, Optional | Specifies an iCalendar UID to search for. Only one event with the given UID will be returned. |
| `maxAttendees` | `Integer` | Query, Optional | The maximum number of attendees to include in the response. If there are more attendees, only the participant is returned.<br><br>**Constraints**: `>= 1` |
| `maxResults` | `Integer` | Query, Optional | Maximum number of events returned on one result page. The number of events in the resulting page may be less than this value. Default is 250, maximum allowed is 2500.<br><br>**Default**: `250`<br><br>**Constraints**: `>= 1`, `<= 2500` |
| `orderBy` | [`EventOrderBy`](../../doc/models/event-order-by.md) | Query, Optional | The order of the events returned in the result. When using orderBy with startTime, singleEvents must be true. |
| `pageToken` | `String` | Query, Optional | Token specifying which result page to return. |
| `privateExtendedProperty` | `String` | Query, Optional | Extended property constraint specified as propertyName=value. Matches only private properties. |
| `q` | `String` | Query, Optional | Free text search terms to find events matching these terms in the summary, description, location, attendee's displayName, and attendee's email. |
| `sharedExtendedProperty` | `String` | Query, Optional | Extended property constraint specified as propertyName=value. Matches only shared properties. |
| `showDeleted` | `Boolean` | Query, Optional | Whether to include deleted events (with status equals "cancelled") in the result. Default is false.<br><br>**Default**: `false` |
| `showHiddenInvitations` | `Boolean` | Query, Optional | Whether to include hidden invitations in the result. Default is false.<br><br>**Default**: `false` |
| `singleEvents` | `Boolean` | Query, Optional | Whether to expand recurring events into instances and only return single one-off events and instances of recurring events. Default is false.<br><br>**Default**: `false` |
| `syncToken` | `String` | Query, Optional | Token obtained from the nextSyncToken field returned on the last page of results from the previous list request. Makes the result contain only entries that have changed since then. Cannot be used together with iCalUID, orderBy, privateExtendedProperty, q, sharedExtendedProperty, timeMin, timeMax, or updatedMin. |
| `timeMax` | `LocalDateTime` | Query, Optional | Upper bound (exclusive) for an event's start time to filter by. Must be an RFC3339 timestamp with mandatory time zone offset. |
| `timeMin` | `LocalDateTime` | Query, Optional | Lower bound (exclusive) for an event's end time to filter by. Must be an RFC3339 timestamp with mandatory time zone offset. |
| `timeZone` | `String` | Query, Optional | Time zone used in the response. Defaults to the time zone of the calendar. |
| `updatedMin` | `LocalDateTime` | Query, Optional | Lower bound for an event's last modification time (RFC3339 timestamp) to filter by. |

## Requires scope

### oauth2

`https://www.googleapis.com/auth/calendar`, `https://www.googleapis.com/auth/calendar.events`, `https://www.googleapis.com/auth/calendar.readonly`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EventList`](../../doc/models/event-list.md).

## Example Usage

```java
String calendarId = "primary";
String iCalUid = "unique-event-id@google.com";
Integer maxAttendees = 1;
Integer maxResults = 1;
EventOrderBy orderBy = EventOrderBy.STARTTIME;
String pageToken = "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA";
String privateExtendedProperty = "projectId=42";
String q = "team lunch";
String sharedExtendedProperty = "sharedKey=sharedValue";
Boolean showDeleted = false;
Boolean showHiddenInvitations = false;
Boolean singleEvents = false;
String syncToken = "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA";
LocalDateTime timeMax = DateTimeHelper.fromRfc8601DateTime("01/15/2024 09:00:00");
LocalDateTime timeMin = DateTimeHelper.fromRfc8601DateTime("01/15/2024 09:00:00");
String timeZone = "America/New_York";
LocalDateTime updatedMin = DateTimeHelper.fromRfc8601DateTime("01/15/2024 09:00:00");

eventsApi.listEventsAsync(calendarId, null, iCalUid, maxAttendees, maxResults, orderBy, pageToken, privateExtendedProperty, q, sharedExtendedProperty, showDeleted, showHiddenInvitations, singleEvents, syncToken, timeMax, timeMin, timeZone, updatedMin).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorResponseError1Exception) {
        ErrorResponseError1Exception errorResponseError1Exception = (ErrorResponseError1Exception) cause;
        errorResponseError1Exception.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "kind": "calendar#events",
  "etag": "\"etag_value\"",
  "summary": "Work Calendar",
  "description": "Shared calendar for the product team.",
  "updated": "2024-01-15T09:00:00Z",
  "timeZone": "America/New_York",
  "nextPageToken": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA",
  "nextSyncToken": "CiAKGjJhbGVydHMvMTIzNDU2Nzg5MA"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request — invalid parameters or request body. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 401 | Authentication required or credentials are invalid. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 403 | Insufficient permissions for the requested resource. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 404 | The requested resource was not found. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |


# Create Event

Creates an event on the specified calendar.

```java
CompletableFuture<ApiResponse<Event>> createEventAsync(
    final String calendarId,
    final Event body,
    final ConferenceDataVersion conferenceDataVersion,
    final Integer maxAttendees,
    final SendUpdates sendUpdates,
    final Boolean supportsAttachments)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendarId` | `String` | Template, Required | Calendar identifier. To retrieve calendar IDs call the calendarList.list method. Use the keyword "primary" to access the primary calendar of the currently logged-in user. |
| `body` | [`Event`](../../doc/models/event.md) | Body, Required | Request body for create an event. |
| `conferenceDataVersion` | [`ConferenceDataVersion`](../../doc/models/conference-data-version.md) | Query, Optional | Version number of conference data supported by the API client. Version 0 assumes no conference data support. Version 1 enables support for copying of ConferenceData as well as creating new conferences using createRequest.<br><br>**Default**: `ConferenceDataVersion.ENUM_0` |
| `maxAttendees` | `Integer` | Query, Optional | The maximum number of attendees to include in the response.<br><br>**Constraints**: `>= 1` |
| `sendUpdates` | [`SendUpdates`](../../doc/models/send-updates.md) | Query, Optional | Whether to send notifications about the creation of the new event. |
| `supportsAttachments` | `Boolean` | Query, Optional | Whether the API client performing the operation supports event attachments. Default is false.<br><br>**Default**: `false` |

## Requires scope

### oauth2

`https://www.googleapis.com/auth/calendar`, `https://www.googleapis.com/auth/calendar.events`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Event`](../../doc/models/event.md).

## Example Usage

```java
String calendarId = "primary";
Event body = new Event.Builder(
    new EventDateTime.Builder()
        .dateTime(DateTimeHelper.fromRfc8601DateTime("2024-01-15T09:00:00Z"))
        .timeZone("America/New_York")
        .build(),
    new EventDateTime.Builder()
        .dateTime(DateTimeHelper.fromRfc8601DateTime("2024-01-15T10:00:00Z"))
        .timeZone("America/New_York")
        .build()
)
.id("abc123")
.summary("Team Weekly Standup")
.description("Weekly sync with the product team.")
.location("123 Main St, City")
.colorId("1")
.sequence(0)
.attendeesOmitted(false)
.guestsCanInviteOthers(true)
.guestsCanModify(false)
.guestsCanSeeOtherGuests(true)
.build();

ConferenceDataVersion conferenceDataVersion = ConferenceDataVersion.ENUM_0;
Integer maxAttendees = 1;
SendUpdates sendUpdates = SendUpdates.NONE;
Boolean supportsAttachments = false;

eventsApi.createEventAsync(calendarId, body, conferenceDataVersion, maxAttendees, sendUpdates, supportsAttachments).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorResponseError1Exception) {
        ErrorResponseError1Exception errorResponseError1Exception = (ErrorResponseError1Exception) cause;
        errorResponseError1Exception.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "kind": "calendar#event",
  "etag": "\"etag_value\"",
  "id": "abc123",
  "htmlLink": "https://example.com",
  "created": "2024-01-15T09:00:00Z",
  "updated": "2024-01-15T09:00:00Z",
  "summary": "Team Weekly Standup",
  "description": "Weekly sync with the product team.",
  "location": "123 Main St, City",
  "colorId": "1",
  "start": {
    "dateTime": "2024-01-15T09:00:00Z",
    "timeZone": "America/New_York"
  },
  "end": {
    "dateTime": "2024-01-15T10:00:00Z",
    "timeZone": "America/New_York"
  },
  "endTimeUnspecified": false,
  "recurringEventId": "abc123",
  "iCalUID": "unique-event-id@google.com",
  "sequence": 0,
  "attendeesOmitted": false,
  "hangoutLink": "https://example.com",
  "guestsCanInviteOthers": true,
  "guestsCanModify": false,
  "guestsCanSeeOtherGuests": true,
  "privateCopy": false,
  "locked": false
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request — invalid parameters or request body. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 401 | Authentication required or credentials are invalid. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 403 | Insufficient permissions for the requested resource. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 404 | The requested resource was not found. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 409 | Conflict — an event with the given ID already exists. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |


# Patch Event

Updates an event using patch semantics. Each patch request consumes three quota units. Only fields specified in the request body are modified; unspecified fields remain unchanged. Array fields, if specified, overwrite existing arrays entirely.

```java
CompletableFuture<ApiResponse<Event>> patchEventAsync(
    final String calendarId,
    final String eventId,
    final Event body,
    final ConferenceDataVersion conferenceDataVersion,
    final Integer maxAttendees,
    final SendUpdates sendUpdates,
    final Boolean supportsAttachments)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendarId` | `String` | Template, Required | Calendar identifier. To retrieve calendar IDs call the calendarList.list method. Use the keyword "primary" to access the primary calendar of the currently logged-in user. |
| `eventId` | `String` | Template, Required | Event identifier. |
| `body` | [`Event`](../../doc/models/event.md) | Body, Required | Request body for update an event. |
| `conferenceDataVersion` | [`ConferenceDataVersion`](../../doc/models/conference-data-version.md) | Query, Optional | Version number of conference data supported by the API client.<br><br>**Default**: `ConferenceDataVersion.ENUM_0` |
| `maxAttendees` | `Integer` | Query, Optional | The maximum number of attendees to include in the response.<br><br>**Constraints**: `>= 1` |
| `sendUpdates` | [`SendUpdates`](../../doc/models/send-updates.md) | Query, Optional | Whether to send notifications about the event update. |
| `supportsAttachments` | `Boolean` | Query, Optional | Whether the API client performing the operation supports event attachments.<br><br>**Default**: `false` |

## Requires scope

### oauth2

`https://www.googleapis.com/auth/calendar`, `https://www.googleapis.com/auth/calendar.events`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Event`](../../doc/models/event.md).

## Example Usage

```java
String calendarId = "primary";
String eventId = "abc123";
Event body = new Event.Builder(
    new EventDateTime.Builder()
        .date(DateTimeHelper.fromSimpleDate("2024-01-15"))
        .dateTime(DateTimeHelper.fromRfc8601DateTime("01/15/2024 09:00:00"))
        .timeZone("America/New_York")
        .build(),
    new EventDateTime.Builder()
        .date(DateTimeHelper.fromSimpleDate("2024-01-15"))
        .dateTime(DateTimeHelper.fromRfc8601DateTime("01/15/2024 09:00:00"))
        .timeZone("America/New_York")
        .build()
)
.id("abc123")
.summary("Team Weekly Standup")
.description("Weekly sync with the product team.")
.location("123 Main St, City")
.colorId("1")
.transparency(EventTransparency.OPAQUE)
.visibility(EventVisibility.ENUM_DEFAULT)
.sequence(0)
.attendeesOmitted(false)
.guestsCanInviteOthers(true)
.guestsCanModify(false)
.guestsCanSeeOtherGuests(true)
.build();

ConferenceDataVersion conferenceDataVersion = ConferenceDataVersion.ENUM_0;
Integer maxAttendees = 1;
SendUpdates sendUpdates = SendUpdates.NONE;
Boolean supportsAttachments = false;

eventsApi.patchEventAsync(calendarId, eventId, body, conferenceDataVersion, maxAttendees, sendUpdates, supportsAttachments).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorResponseError1Exception) {
        ErrorResponseError1Exception errorResponseError1Exception = (ErrorResponseError1Exception) cause;
        errorResponseError1Exception.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "kind": "calendar#event",
  "etag": "\"etag_value\"",
  "id": "abc123",
  "htmlLink": "https://example.com",
  "created": "2024-01-15T09:00:00Z",
  "updated": "2024-01-15T09:00:00Z",
  "summary": "Team Weekly Standup",
  "description": "Weekly sync with the product team.",
  "location": "123 Main St, City",
  "colorId": "1",
  "start": {
    "dateTime": "2024-01-15T09:00:00Z",
    "timeZone": "America/New_York"
  },
  "end": {
    "dateTime": "2024-01-15T10:00:00Z",
    "timeZone": "America/New_York"
  },
  "endTimeUnspecified": false,
  "recurringEventId": "abc123",
  "iCalUID": "unique-event-id@google.com",
  "sequence": 0,
  "attendeesOmitted": false,
  "hangoutLink": "https://example.com",
  "guestsCanInviteOthers": true,
  "guestsCanModify": false,
  "guestsCanSeeOtherGuests": true,
  "privateCopy": false,
  "locked": false
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request — invalid parameters or request body. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 401 | Authentication required or credentials are invalid. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 403 | Insufficient permissions for the requested resource. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 404 | The requested resource was not found. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |


# Delete Event

Deletes an event from the specified calendar.

```java
CompletableFuture<ApiResponse<Void>> deleteEventAsync(
    final String calendarId,
    final String eventId,
    final SendUpdates sendUpdates)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendarId` | `String` | Template, Required | Calendar identifier. To retrieve calendar IDs call the calendarList.list method. Use the keyword "primary" to access the primary calendar of the currently logged-in user. |
| `eventId` | `String` | Template, Required | Event identifier. |
| `sendUpdates` | [`SendUpdates`](../../doc/models/send-updates.md) | Query, Optional | Guests who should receive notifications about the deletion of the event. |

## Requires scope

### oauth2

`https://www.googleapis.com/auth/calendar`, `https://www.googleapis.com/auth/calendar.events`

## Response Type

`void`

## Example Usage

```java
String calendarId = "primary";
String eventId = "abc123";
SendUpdates sendUpdates = SendUpdates.NONE;

eventsApi.deleteEventAsync(calendarId, eventId, sendUpdates).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorResponseError1Exception) {
        ErrorResponseError1Exception errorResponseError1Exception = (ErrorResponseError1Exception) cause;
        errorResponseError1Exception.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request — invalid parameters or request body. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 401 | Authentication required or credentials are invalid. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 403 | Insufficient permissions for the requested resource. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 404 | The requested resource was not found. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 410 | Event has already been deleted. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |


# Watch Events

Sets up a push notification channel to watch for changes to events on the specified calendar. When events change, a POST notification is sent to the specified address.

```java
CompletableFuture<ApiResponse<Channel>> watchEventsAsync(
    final String calendarId,
    final WatchRequest body,
    final List<EventType> eventTypes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendarId` | `String` | Template, Required | Calendar identifier. To retrieve calendar IDs call the calendarList.list method. Use the keyword "primary" to access the primary calendar of the currently logged-in user. |
| `body` | [`WatchRequest`](../../doc/models/watch-request.md) | Body, Required | Request body for watch for event changes. |
| `eventTypes` | [`List<EventType>`](../../doc/models/event-type.md) | Query, Optional | Filters which event types to watch for changes. |

## Requires scope

### oauth2

`https://www.googleapis.com/auth/calendar`, `https://www.googleapis.com/auth/calendar.events`, `https://www.googleapis.com/auth/calendar.readonly`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Channel`](../../doc/models/channel.md).

## Example Usage

```java
String calendarId = "primary";
WatchRequest body = new WatchRequest.Builder(
    "01234567-89ab-cdef-0123-456789abcdef",
    ChannelType.WEB_HOOK,
    "https://example.com/calendar-webhook"
)
.token("my-verification-token")
.build();

eventsApi.watchEventsAsync(calendarId, body, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorResponseError1Exception) {
        ErrorResponseError1Exception errorResponseError1Exception = (ErrorResponseError1Exception) cause;
        errorResponseError1Exception.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "kind": "api#channel",
  "id": "01234567-89ab-cdef-0123-456789abcdef",
  "resourceId": "o3hgv1538sdjfh",
  "resourceUri": "https://www.googleapis.com/calendar/v3/calendars/primary/events",
  "token": "my-verification-token",
  "expiration": 1735689600000
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request — invalid parameters or request body. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 401 | Authentication required or credentials are invalid. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 403 | Insufficient permissions for the requested resource. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 404 | The requested resource was not found. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |

