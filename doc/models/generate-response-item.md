
# Generate Response Item

*This model accepts additional fields of type Object.*

## Structure

`GenerateResponseItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Imei` | `String` | Optional | - | String getImei() | setImei(String imei) |
| `Credential` | [`GenerateResponseItemCredential`](../../doc/models/generate-response-item-credential.md) | Optional | - | GenerateResponseItemCredential getCredential() | setCredential(GenerateResponseItemCredential credential) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "imei": "100096454851324",
  "credential": {
    "username": "username6",
    "password": "password0",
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

