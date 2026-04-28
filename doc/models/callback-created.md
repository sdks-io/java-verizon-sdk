
# Callback Created

*This model accepts additional fields of type Object.*

## Structure

`CallbackCreated`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountName` | [`HplAccountname`](../../doc/models/hpl-accountname.md) | Required | The numeric name of the account and must include leading zeroes. | HplAccountname getAccountName() | setAccountName(HplAccountname accountName) |
| `Name` | `String` | Required | The name of the callback service, which identifies the type and format of messages that will be sent to the registered URL. | String getName() | setName(String name) |
| `Url` | `String` | Optional | The address of the callback listening service where the ThingSpace Platform will send callback messages for the service type. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "accountName": {
    "accountName": "0000123456-00001",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "name": "BullseyeReporting",
  "url": "https://tsustgtests.mocklab.io/notifications/bullseye",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

