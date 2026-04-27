
# Event Source

Source from which the event was created — for example, a web page or an email message.

*This model accepts additional fields of type Object.*

## Structure

`EventSource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Url` | `String` | Optional | URL of the source pointing to a resource. | String getUrl() | setUrl(String url) |
| `Title` | `String` | Optional | Title of the source (e.g. a web page or email subject). | String getTitle() | setTitle(String title) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "url": "https://example.com",
  "title": "Project Planning Sheet",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

