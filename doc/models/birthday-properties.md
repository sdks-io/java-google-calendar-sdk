
# Birthday Properties

Birthday or special event data. Used if eventType is birthday.

*This model accepts additional fields of type Object.*

## Structure

`BirthdayProperties`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Contact` | `String` | Optional | Resource name of the contact this birthday event is linked to. | String getContact() | setContact(String contact) |
| `Type` | [`BirthdayType`](../../doc/models/birthday-type.md) | Optional | Type of birthday or special event. | BirthdayType getType() | setType(BirthdayType type) |
| `CustomTypeName` | `String` | Optional | Custom type label if type is "custom". | String getCustomTypeName() | setCustomTypeName(String customTypeName) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "contact": "people/c123456789",
  "customTypeName": "Wedding Anniversary",
  "type": "anniversary",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

