
# Conference Solution Key

Identifies a conference solution type.

*This model accepts additional fields of type Object.*

## Structure

`ConferenceSolutionKey`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Optional | The conference solution type (e.g. "hangoutsMeet", "eventHangout"). | String getType() | setType(String type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "hangoutsMeet",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

