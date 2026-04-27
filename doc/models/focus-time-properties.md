
# Focus Time Properties

Focus time event data. Used if eventType is focusTime.

*This model accepts additional fields of type Object.*

## Structure

`FocusTimeProperties`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AutoDeclineMode` | [`AutoDeclineMode`](../../doc/models/auto-decline-mode.md) | Optional | Whether to auto-decline conflicting meeting invitations. | AutoDeclineMode getAutoDeclineMode() | setAutoDeclineMode(AutoDeclineMode autoDeclineMode) |
| `DeclineMessage` | `String` | Optional | Response message to set when auto-declining invitations. | String getDeclineMessage() | setDeclineMessage(String declineMessage) |
| `ChatStatus` | [`ChatStatus`](../../doc/models/chat-status.md) | Optional | Chat status during focus time. | ChatStatus getChatStatus() | setChatStatus(ChatStatus chatStatus) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "declineMessage": "Resource not found.",
  "autoDeclineMode": "declineOnlyNewConflictingInvitations",
  "chatStatus": "available",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

