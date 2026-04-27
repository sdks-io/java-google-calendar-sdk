
# Working Location Properties

Working location event data. Used if eventType is workingLocation.

*This model accepts additional fields of type Object.*

## Structure

`WorkingLocationProperties`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`WorkingLocationType`](../../doc/models/working-location-type.md) | Optional | Type of working location. | WorkingLocationType getType() | setType(WorkingLocationType type) |
| `HomeOffice` | `Object` | Optional | Indicates working from home. Present if type is homeOffice. Value is always an empty object. | Object getHomeOffice() | setHomeOffice(Object homeOffice) |
| `OfficeLocation` | [`OfficeLocation`](../../doc/models/office-location.md) | Optional | Office location details for a working location event. | OfficeLocation getOfficeLocation() | setOfficeLocation(OfficeLocation officeLocation) |
| `CustomLocation` | [`CustomLocation`](../../doc/models/custom-location.md) | Optional | Custom location details for a working location event. | CustomLocation getCustomLocation() | setCustomLocation(CustomLocation customLocation) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "officeLocation",
  "homeOffice": {
    "key1": "val1",
    "key2": "val2"
  },
  "officeLocation": {
    "buildingId": "buildingId2",
    "floorId": "floorId6",
    "floorSectionId": "floorSectionId6",
    "deskId": "deskId8",
    "label": "label0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "customLocation": {
    "label": "label0",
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

