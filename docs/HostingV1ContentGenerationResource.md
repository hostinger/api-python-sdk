# HostingV1ContentGenerationResource

State of an AI image generation for a website and, once completed, its result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**generation_id** | **str** | Generation ID (UUID) used to poll for the result | 
**type** | **str** | Kind of generation | 
**status** | **str** | &#x60;in-progress&#x60; while the generation is still running, &#x60;completed&#x60; once &#x60;result&#x60; is available, &#x60;failed&#x60; when the generation stopped without a result. | 
**result** | [**HostingV1ContentGeneratedImagesResource**](HostingV1ContentGeneratedImagesResource.md) |  | 

## Example

```python
from hostinger_api.models.hosting_v1_content_generation_resource import HostingV1ContentGenerationResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1ContentGenerationResource from a JSON string
hosting_v1_content_generation_resource_instance = HostingV1ContentGenerationResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1ContentGenerationResource.to_json())

# convert the object into a dict
hosting_v1_content_generation_resource_dict = hosting_v1_content_generation_resource_instance.to_dict()
# create an instance of HostingV1ContentGenerationResource from a dict
hosting_v1_content_generation_resource_from_dict = HostingV1ContentGenerationResource.from_dict(hosting_v1_content_generation_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


