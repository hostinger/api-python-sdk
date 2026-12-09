# InlineObject4


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Message of the error | 
**job_id** | **str** | Job ID (UUID) of the job that is already queued or running | 
**correlation_id** | **str** | Request correlation ID | [optional] 

## Example

```python
from hostinger_api.models.inline_object4 import InlineObject4

# TODO update the JSON string below
json = "{}"
# create an instance of InlineObject4 from a JSON string
inline_object4_instance = InlineObject4.from_json(json)
# print the JSON string representation of the object
print(InlineObject4.to_json())

# convert the object into a dict
inline_object4_dict = inline_object4_instance.to_dict()
# create an instance of InlineObject4 from a dict
inline_object4_from_dict = InlineObject4.from_dict(inline_object4_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


