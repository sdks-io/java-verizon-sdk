
# Aggregate Usage Item

Contains usage information per device.

*This model accepts additional fields of type Object.*

## Structure

`AggregateUsageItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Imei` | [`HplImei`](../../doc/models/hpl-imei.md) | Optional | The International Mobile Equipment Identifier of the device. | HplImei getImei() | setImei(HplImei imei) |
| `NumberOfSessions` | `Integer` | Optional | Number of sessions established by the device reporting usage. | Integer getNumberOfSessions() | setNumberOfSessions(Integer numberOfSessions) |
| `BytesTransferred` | `Integer` | Optional | The amount of data transferred by the device reporting usage, measured in Bytes. | Integer getBytesTransferred() | setBytesTransferred(Integer bytesTransferred) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "numberOfSessions": 1,
  "bytesTransferred": 2057,
  "imei": {
    "imei": "imei0",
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

