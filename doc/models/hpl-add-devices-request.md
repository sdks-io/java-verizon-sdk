
# Hpl Add Devices Request

Request to add the devices.

*This model accepts additional fields of type Object.*

## Structure

`HplAddDevicesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `State` | `String` | Required | The initial service state for the devices. The only valid state is "Preactive." | String getState() | setState(String state) |
| `DevicesToAdd` | [`List<HplAccountDeviceList>`](../../doc/models/hpl-account-device-list.md) | Required | The devices that you want to add. | List<HplAccountDeviceList> getDevicesToAdd() | setDevicesToAdd(List<HplAccountDeviceList> devicesToAdd) |
| `AccountName` | [`HplAccountname`](../../doc/models/hpl-accountname.md) | Optional | The numeric name of the account and must include leading zeroes. | HplAccountname getAccountName() | setAccountName(HplAccountname accountName) |
| `CustomFields` | [`List<HplCustomFields>`](../../doc/models/hpl-custom-fields.md) | Optional | The names and values for any custom fields that you want set for the devices as they are added to the account. | List<HplCustomFields> getCustomFields() | setCustomFields(List<HplCustomFields> customFields) |
| `GroupName` | `String` | Optional | The name of a device group to add the devices to. They are added to the default device group if you don't include this parameter. | String getGroupName() | setGroupName(String groupName) |
| `SkuNumber` | `String` | Optional | The Stock Keeping Unit (SKU) number of a 4G device type with an embedded SIM. | String getSkuNumber() | setSkuNumber(String skuNumber) |
| `SmsrOid` | `String` | Optional | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `32`, *Pattern*: `^[A-Za-z0-9]{3,32}$` | String getSmsrOid() | setSmsrOid(String smsrOid) |
| `NumberOfVirtualImei` | `Integer` | Optional | numberOfVirtualImei. | Integer getNumberOfVirtualImei() | setNumberOfVirtualImei(Integer numberOfVirtualImei) |
| `UploadType` | `String` | Optional | uploadType. | String getUploadType() | setUploadType(String uploadType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "state": "preactive",
  "devicesToAdd": [
    {
      "deviceIds": [
        {
          "kind": "imei",
          "id": "709000000000372",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "kind": "iccid",
          "id": "80000000000000000009",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ]
    },
    {
      "deviceIds": [
        {
          "kind": "imei",
          "id": "709000000000372",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "kind": "iccid",
          "id": "80000000000000000009",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ]
    }
  ],
  "customFields": [
    {
      "key": "CustomField2",
      "value": "SuperVend"
    }
  ],
  "groupName": "West Region",
  "numberOfVirtualImei": 1,
  "accountName": {
    "accountName": "accountName8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "skuNumber": "skuNumber2",
  "smsrOid": "smsrOid6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

