# ReachV1FormsFormFieldResource

A custom contact field the published form design submits.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** |  | [optional] 
**label** | **str** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_forms_form_field_resource import ReachV1FormsFormFieldResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1FormsFormFieldResource from a JSON string
reach_v1_forms_form_field_resource_instance = ReachV1FormsFormFieldResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1FormsFormFieldResource.to_json())

# convert the object into a dict
reach_v1_forms_form_field_resource_dict = reach_v1_forms_form_field_resource_instance.to_dict()
# create an instance of ReachV1FormsFormFieldResource from a dict
reach_v1_forms_form_field_resource_from_dict = ReachV1FormsFormFieldResource.from_dict(reach_v1_forms_form_field_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


