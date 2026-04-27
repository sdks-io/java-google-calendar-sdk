
# Conference Solution

Conference solution information, such as Google Meet.

*This model accepts additional fields of type Object.*

## Structure

`ConferenceSolution`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Key` | [`ConferenceSolutionKey`](../../doc/models/conference-solution-key.md) | Optional | Identifies a conference solution type. | ConferenceSolutionKey getKey() | setKey(ConferenceSolutionKey key) |
| `Name` | `String` | Optional | User-visible name of the conference solution. | String getName() | setName(String name) |
| `IconUri` | `String` | Optional | User-visible icon for this solution. | String getIconUri() | setIconUri(String iconUri) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "name": "Google Meet",
  "iconUri": "https://example.com",
  "key": {
    "type": "type0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

