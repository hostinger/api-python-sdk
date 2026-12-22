# GPUV1LlmModelLlmModelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | LLM model ID | [optional] 
**name** | **str** |  | [optional] 
**provider** | **str** |  | [optional] 
**capabilities** | **List[str]** |  | [optional] 
**description** | **str** |  | [optional] 
**is_popular** | **bool** |  | [optional] 
**min_price_per_hour** | **int** | Lowest hourly price among the model variants, in credit cents (100 &#x3D; 1 credit) | [optional] 
**dark_image_id** | **str** | Dark theme icon image ID | [optional] 
**light_image_id** | **str** | Light theme icon image ID | [optional] 

## Example

```python
from hostinger_api.models.gpuv1_llm_model_llm_model_resource import GPUV1LlmModelLlmModelResource

# TODO update the JSON string below
json = "{}"
# create an instance of GPUV1LlmModelLlmModelResource from a JSON string
gpuv1_llm_model_llm_model_resource_instance = GPUV1LlmModelLlmModelResource.from_json(json)
# print the JSON string representation of the object
print(GPUV1LlmModelLlmModelResource.to_json())

# convert the object into a dict
gpuv1_llm_model_llm_model_resource_dict = gpuv1_llm_model_llm_model_resource_instance.to_dict()
# create an instance of GPUV1LlmModelLlmModelResource from a dict
gpuv1_llm_model_llm_model_resource_from_dict = GPUV1LlmModelLlmModelResource.from_dict(gpuv1_llm_model_llm_model_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


