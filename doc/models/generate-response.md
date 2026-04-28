
# Generate Response

*This model accepts additional fields of type Object.*

## Structure

`GenerateResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Items` | [`List<GenerateResponseItem>`](../../doc/models/generate-response-item.md) | Optional | - | List<GenerateResponseItem> getItems() | setItems(List<GenerateResponseItem> items) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "items": [
    {
      "imei": "imei8",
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
    },
    {
      "imei": "imei8",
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
    },
    {
      "imei": "imei8",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

