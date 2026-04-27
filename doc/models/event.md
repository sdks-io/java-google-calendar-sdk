
# Event

A Google Calendar event resource.

*This model accepts additional fields of type Object.*

## Structure

`Event`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Kind` | `String` | Optional | Type of the resource.<br><br>**Default**: `"calendar#event"` | String getKind() | setKind(String kind) |
| `Etag` | `String` | Optional | ETag of the resource. | String getEtag() | setEtag(String etag) |
| `Id` | `String` | Optional | Opaque identifier of the event. When creating new single or recurring events, you can specify their IDs. Event IDs must be between 5 and 1024 characters long and consist of lower-case base32hex characters (a-v, 0-9).<br><br>**Constraints**: *Pattern*: `^[a-v0-9]{5,1024}$` | String getId() | setId(String id) |
| `Status` | [`EventStatus`](../../doc/models/event-status.md) | Optional | Status of the event. | EventStatus getStatus() | setStatus(EventStatus status) |
| `HtmlLink` | `String` | Optional | Absolute link to this event in the Google Calendar Web UI. | String getHtmlLink() | setHtmlLink(String htmlLink) |
| `Created` | `LocalDateTime` | Optional | Creation time of the event (RFC3339). | LocalDateTime getCreated() | setCreated(LocalDateTime created) |
| `Updated` | `LocalDateTime` | Optional | Last modification time of the event (RFC3339). | LocalDateTime getUpdated() | setUpdated(LocalDateTime updated) |
| `Summary` | `String` | Optional | Title of the event. | String getSummary() | setSummary(String summary) |
| `Description` | `String` | Optional | Description of the event. Can contain HTML. | String getDescription() | setDescription(String description) |
| `Location` | `String` | Optional | Geographic location of the event as free-form text. | String getLocation() | setLocation(String location) |
| `ColorId` | `String` | Optional | The color of the event. This is an ID referring to an entry in the event section of the colors definition. | String getColorId() | setColorId(String colorId) |
| `Creator` | [`Person`](../../doc/models/person.md) | Optional | Identifies a person associated with the event, such as the creator or organizer. | Person getCreator() | setCreator(Person creator) |
| `Organizer` | [`Person`](../../doc/models/person.md) | Optional | Identifies a person associated with the event, such as the creator or organizer. | Person getOrganizer() | setOrganizer(Person organizer) |
| `Start` | [`EventDateTime`](../../doc/models/event-date-time.md) | Required | A timestamp marking the start or end of an event. For all-day events, use date; for timed events, use dateTime. | EventDateTime getStart() | setStart(EventDateTime start) |
| `End` | [`EventDateTime`](../../doc/models/event-date-time.md) | Required | A timestamp marking the start or end of an event. For all-day events, use date; for timed events, use dateTime. | EventDateTime getEnd() | setEnd(EventDateTime end) |
| `EndTimeUnspecified` | `Boolean` | Optional | Whether the end time is actually unspecified.<br><br>**Default**: `false` | Boolean getEndTimeUnspecified() | setEndTimeUnspecified(Boolean endTimeUnspecified) |
| `Recurrence` | `List<String>` | Optional | List of RRULE, EXRULE, RDATE, and EXDATE lines for a recurring event, as specified in RFC 5545. This field is omitted for single events or instances of recurring events. | List<String> getRecurrence() | setRecurrence(List<String> recurrence) |
| `RecurringEventId` | `String` | Optional | For an instance of a recurring event, this is the ID of the recurring event to which this instance belongs. | String getRecurringEventId() | setRecurringEventId(String recurringEventId) |
| `OriginalStartTime` | [`EventDateTime`](../../doc/models/event-date-time.md) | Optional | A timestamp marking the start or end of an event. For all-day events, use date; for timed events, use dateTime. | EventDateTime getOriginalStartTime() | setOriginalStartTime(EventDateTime originalStartTime) |
| `Transparency` | [`EventTransparency`](../../doc/models/event-transparency.md) | Optional | Whether the event blocks time on the calendar. "opaque" means the event does block time; "transparent" means it does not.<br><br>**Default**: `EventTransparency.OPAQUE` | EventTransparency getTransparency() | setTransparency(EventTransparency transparency) |
| `Visibility` | [`EventVisibility`](../../doc/models/event-visibility.md) | Optional | Visibility of the event.<br><br>**Default**: `EventVisibility.ENUM_DEFAULT` | EventVisibility getVisibility() | setVisibility(EventVisibility visibility) |
| `ICalUid` | `String` | Optional | Event unique identifier as defined in RFC 5545. | String getICalUid() | setICalUid(String iCalUid) |
| `Sequence` | `Integer` | Optional | Sequence number as per iCalendar. | Integer getSequence() | setSequence(Integer sequence) |
| `Attendees` | [`List<Attendee>`](../../doc/models/attendee.md) | Optional | The attendees of the event. | List<Attendee> getAttendees() | setAttendees(List<Attendee> attendees) |
| `AttendeesOmitted` | `Boolean` | Optional | Whether attendees may have been omitted from the event's representation.<br><br>**Default**: `false` | Boolean getAttendeesOmitted() | setAttendeesOmitted(Boolean attendeesOmitted) |
| `HangoutLink` | `String` | Optional | An absolute link to the Google Hangout associated with this event (deprecated in favor of conferenceData). | String getHangoutLink() | setHangoutLink(String hangoutLink) |
| `ConferenceData` | [`ConferenceData`](../../doc/models/conference-data.md) | Optional | Information about a conference (e.g. Google Meet). | ConferenceData getConferenceData() | setConferenceData(ConferenceData conferenceData) |
| `GuestsCanInviteOthers` | `Boolean` | Optional | Whether attendees other than the organizer can invite others.<br><br>**Default**: `true` | Boolean getGuestsCanInviteOthers() | setGuestsCanInviteOthers(Boolean guestsCanInviteOthers) |
| `GuestsCanModify` | `Boolean` | Optional | Whether attendees other than the organizer can modify the event.<br><br>**Default**: `false` | Boolean getGuestsCanModify() | setGuestsCanModify(Boolean guestsCanModify) |
| `GuestsCanSeeOtherGuests` | `Boolean` | Optional | Whether attendees other than the organizer can see who the event's attendees are.<br><br>**Default**: `true` | Boolean getGuestsCanSeeOtherGuests() | setGuestsCanSeeOtherGuests(Boolean guestsCanSeeOtherGuests) |
| `PrivateCopy` | `Boolean` | Optional | If set to true, event propagation is disabled.<br><br>**Default**: `false` | Boolean getPrivateCopy() | setPrivateCopy(Boolean privateCopy) |
| `Locked` | `Boolean` | Optional | Whether this is a locked event copy where no changes can be made.<br><br>**Default**: `false` | Boolean getLocked() | setLocked(Boolean locked) |
| `Reminders` | [`EventReminders`](../../doc/models/event-reminders.md) | Optional | Information about the event's reminders. | EventReminders getReminders() | setReminders(EventReminders reminders) |
| `Source` | [`EventSource`](../../doc/models/event-source.md) | Optional | Source from which the event was created — for example, a web page or an email message. | EventSource getSource() | setSource(EventSource source) |
| `EventType` | [`EventType`](../../doc/models/event-type.md) | Optional | The specific type of event. | EventType getEventType() | setEventType(EventType eventType) |
| `ExtendedProperties` | [`ExtendedProperties`](../../doc/models/extended-properties.md) | Optional | Extended properties of the event. | ExtendedProperties getExtendedProperties() | setExtendedProperties(ExtendedProperties extendedProperties) |
| `Attachments` | [`List<Attachment>`](../../doc/models/attachment.md) | Optional | File attachments for the event. Maximum 25 attachments per event.<br><br>**Constraints**: *Maximum Items*: `25` | List<Attachment> getAttachments() | setAttachments(List<Attachment> attachments) |
| `BirthdayProperties` | [`BirthdayProperties`](../../doc/models/birthday-properties.md) | Optional | Birthday or special event data. Used if eventType is birthday. | BirthdayProperties getBirthdayProperties() | setBirthdayProperties(BirthdayProperties birthdayProperties) |
| `OutOfOfficeProperties` | [`OutOfOfficeProperties`](../../doc/models/out-of-office-properties.md) | Optional | Out-of-office event data. Used if eventType is outOfOffice. | OutOfOfficeProperties getOutOfOfficeProperties() | setOutOfOfficeProperties(OutOfOfficeProperties outOfOfficeProperties) |
| `FocusTimeProperties` | [`FocusTimeProperties`](../../doc/models/focus-time-properties.md) | Optional | Focus time event data. Used if eventType is focusTime. | FocusTimeProperties getFocusTimeProperties() | setFocusTimeProperties(FocusTimeProperties focusTimeProperties) |
| `WorkingLocationProperties` | [`WorkingLocationProperties`](../../doc/models/working-location-properties.md) | Optional | Working location event data. Used if eventType is workingLocation. | WorkingLocationProperties getWorkingLocationProperties() | setWorkingLocationProperties(WorkingLocationProperties workingLocationProperties) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "kind": "calendar#event",
  "etag": "\"etag_value\"",
  "id": "abc123",
  "htmlLink": "https://example.com",
  "created": "01/15/2024 09:00:00",
  "updated": "01/15/2024 09:00:00",
  "summary": "Team Weekly Standup",
  "description": "Weekly sync with the product team.",
  "location": "123 Main St, City",
  "colorId": "1",
  "start": {
    "date": "2024-01-15",
    "dateTime": "01/15/2024 09:00:00",
    "timeZone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "end": {
    "date": "2024-01-15",
    "dateTime": "01/15/2024 09:00:00",
    "timeZone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "endTimeUnspecified": false,
  "recurringEventId": "abc123",
  "transparency": "opaque",
  "visibility": "default",
  "iCalUID": "unique-event-id@google.com",
  "sequence": 0,
  "attendeesOmitted": false,
  "hangoutLink": "https://example.com",
  "guestsCanInviteOthers": true,
  "guestsCanModify": false,
  "guestsCanSeeOtherGuests": true,
  "privateCopy": false,
  "locked": false,
  "status": "cancelled",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

