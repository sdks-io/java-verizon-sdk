
# Bullseye Service Request

Account number and list of devices.

*This model accepts additional fields of type Object.*

## Structure

`BullseyeServiceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DeviceList` | [`List<DeviceServiceRequest>`](../../doc/models/device-service-request.md) | Required | A list of devices. | List<DeviceServiceRequest> getDeviceList() | setDeviceList(List<DeviceServiceRequest> deviceList) |
| `AccountNumber` | [`HplAccountnumber`](../../doc/models/hpl-accountnumber.md) | Required | The numeric ID of the account and must include leading zeroes. This value is indentical to `accountName`. | HplAccountnumber getAccountNumber() | setAccountNumber(HplAccountnumber accountNumber) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "deviceList": [
    {
      "imei": {
        "imei": "709000000000372",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "BullseyeEnable": {
        "BullseyeEnable": true,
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
  ],
  "accountNumber": {
    "accountNumber": "0000123456-00001",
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

