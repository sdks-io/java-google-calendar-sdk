
# Office Location

Office location details for a working location event.

*This model accepts additional fields of type Object.*

## Structure

`OfficeLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BuildingId` | `String` | Optional | Building identifier. | String getBuildingId() | setBuildingId(String buildingId) |
| `FloorId` | `String` | Optional | Floor identifier. | String getFloorId() | setFloorId(String floorId) |
| `FloorSectionId` | `String` | Optional | Floor section identifier. | String getFloorSectionId() | setFloorSectionId(String floorSectionId) |
| `DeskId` | `String` | Optional | Desk identifier. | String getDeskId() | setDeskId(String deskId) |
| `Label` | `String` | Optional | Office name displayed in Calendar Web and Mobile clients. | String getLabel() | setLabel(String label) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "buildingId": "abc123",
  "floorId": "abc123",
  "floorSectionId": "abc123",
  "deskId": "abc123",
  "label": "Main Campus - Building A",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

