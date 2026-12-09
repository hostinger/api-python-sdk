# InlineObject3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Message of the error | 
**backup_request_id** | **str** | ID (UUID) of the backup request that is already pending | 
**correlation_id** | **str** | Request correlation ID | [optional] 

## Example

```python
from hostinger_api.models.inline_object3 import InlineObject3

# TODO update the JSON string below
json = "{}"
# create an instance of InlineObject3 from a JSON string
inline_object3_instance = InlineObject3.from_json(json)
# print the JSON string representation of the object
print(InlineObject3.to_json())

# convert the object into a dict
inline_object3_dict = inline_object3_instance.to_dict()
# create an instance of InlineObject3 from a dict
inline_object3_from_dict = InlineObject3.from_dict(inline_object3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


