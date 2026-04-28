
# Retrieve Response

*This model accepts additional fields of type Object.*

## Structure

`RetrieveResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Items` | [`List<RetrieveResponseItem>`](../../doc/models/retrieve-response-item.md) | Optional | - | List<RetrieveResponseItem> getItems() | setItems(List<RetrieveResponseItem> items) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "items": [
    {
      "imei": "imei8",
      "username": "username2",
      "failure": "failure8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "imei": "imei8",
      "username": "username2",
      "failure": "failure8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "imei": "imei8",
      "username": "username2",
      "failure": "failure8",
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

