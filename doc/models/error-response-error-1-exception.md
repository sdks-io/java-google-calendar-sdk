
# Error Response Error 1 Exception

Standard Google API error response wrapper.

*This model accepts additional fields of type Object.*

## Structure

`ErrorResponseError1Exception`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Error` | [`ErrorResponseError`](../../doc/models/error-response-error.md) | Optional | Error details. | ErrorResponseError getError() | setError(ErrorResponseError error) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "error": {
    "code": 24,
    "message": "message4",
    "errors": [
      {
        "domain": "domain6",
        "reason": "reason4",
        "message": "message0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "domain": "domain6",
        "reason": "reason4",
        "message": "message0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "domain": "domain6",
        "reason": "reason4",
        "message": "message0",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

