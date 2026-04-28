
# Hpl Device Id

Identifier object pairs of kind/id

*This model accepts additional fields of type Object.*

## Structure

`HplDeviceId`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Kind` | `String` | Optional | The type of ID. This can be IMEI or ICCID. | String getKind() | setKind(String kind) |
| `Id` | `String` | Optional | The ID value. | String getId() | setId(String id) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "kind": "kind4",
  "id": "id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

