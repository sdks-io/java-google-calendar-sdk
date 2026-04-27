
# Error Response Error

Error details.

*This model accepts additional fields of type Object.*

## Structure

`ErrorResponseError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `Integer` | Optional | HTTP status code. | Integer getCode() | setCode(Integer code) |
| `Message` | `String` | Optional | A human-readable description of the error. | String getMessage() | setMessage(String message) |
| `Errors` | [`List<ErrorResponseErrorErrorsItems>`](../../doc/models/error-response-error-errors-items.md) | Optional | List of individual errors. | List<ErrorResponseErrorErrorsItems> getErrors() | setErrors(List<ErrorResponseErrorErrorsItems> errors) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": 404,
  "message": "Resource not found.",
  "errors": [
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
}
```

