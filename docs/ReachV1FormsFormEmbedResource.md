# ReachV1FormsFormEmbedResource

Code to paste into a website to show this form. Add `script` once to the main template of the site, before the `</body>` tag. For a form, also place `container` wherever the form should appear. A popup needs only `script`, so `container` is null.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**script** | **str** |  | [optional] 
**container** | **str** |  | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_forms_form_embed_resource import ReachV1FormsFormEmbedResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1FormsFormEmbedResource from a JSON string
reach_v1_forms_form_embed_resource_instance = ReachV1FormsFormEmbedResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1FormsFormEmbedResource.to_json())

# convert the object into a dict
reach_v1_forms_form_embed_resource_dict = reach_v1_forms_form_embed_resource_instance.to_dict()
# create an instance of ReachV1FormsFormEmbedResource from a dict
reach_v1_forms_form_embed_resource_from_dict = ReachV1FormsFormEmbedResource.from_dict(reach_v1_forms_form_embed_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


