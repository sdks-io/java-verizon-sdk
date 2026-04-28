
# Aggregate Session Report

Session and usage details for up to 10 devices.

*This model accepts additional fields of type Object.*

## Structure

`AggregateSessionReport`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Txid` | `String` | Required | A unique string that associates the request with the location report information that is sent in asynchronous callback message.ThingSpace will send a separate callback message for each device that was in the request. All of the callback messages will have the same txid. | String getTxid() | setTxid(String txid) |
| `Usage` | [`List<AggregateUsageItem>`](../../doc/models/aggregate-usage-item.md) | Optional | Contains usage per device.<br><br>**Constraints**: *Unique Items Required* | List<AggregateUsageItem> getUsage() | setUsage(List<AggregateUsageItem> usage) |
| `Errors` | [`List<AggregateUsageError>`](../../doc/models/aggregate-usage-error.md) | Optional | An object containing any errors reported by the device.<br><br>**Constraints**: *Unique Items Required* | List<AggregateUsageError> getErrors() | setErrors(List<AggregateUsageError> errors) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "txid": "txid8",
  "usage": [
    {
      "imei": {
        "imei": "imei0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "numberOfSessions": 70,
      "bytesTransferred": 158,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "imei": {
        "imei": "imei0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "numberOfSessions": 70,
      "bytesTransferred": 158,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "errors": [
    {
      "imei": {
        "imei": "imei0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "errorMessage": "errorMessage8",
      "errorResponse": null,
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

