
# Credentials Request

*This model accepts additional fields of type Object.*

## Structure

`CredentialsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ecpd` | `String` | Required | Enterprise Customer Profile ID | String getEcpd() | setEcpd(String ecpd) |
| `AccountNumber` | `String` | Required | Billing Account Number | String getAccountNumber() | setAccountNumber(String accountNumber) |
| `Items` | [`List<DeviceCredentialRequestItem>`](../../doc/models/device-credential-request-item.md) | Required | List of devices (1-50 items)<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `50` | List<DeviceCredentialRequestItem> getItems() | setItems(List<DeviceCredentialRequestItem> items) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "ECPD": "3161585",
  "accountNumber": "0844021539-00001",
  "items": [
    {
      "imei": "221000008775573",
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

