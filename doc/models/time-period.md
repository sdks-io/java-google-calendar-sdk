
# Time Period

A time range representing a busy period.

*This model accepts additional fields of type Object.*

## Structure

`TimePeriod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Start` | `LocalDateTime` | Optional | The start of the busy time period (inclusive). | LocalDateTime getStart() | setStart(LocalDateTime start) |
| `End` | `LocalDateTime` | Optional | The end of the busy time period (exclusive). | LocalDateTime getEnd() | setEnd(LocalDateTime end) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "start": "01/15/2024 09:00:00",
  "end": "01/15/2024 09:00:00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

