# GPUV1LlmModelVariantPoolGroupResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | GPU pool group ID, used as &#x60;pool_group_id&#x60; when creating an LLM instance | [optional] 
**name** | **str** | GPU model | [optional] 
**is_available** | **bool** | Whether the variant can be booked on this GPU group right now | [optional] 
**min_price_per_hour** | **int** | Lowest hourly price on this GPU group, in credit cents (100 &#x3D; 1 credit) | [optional] 

## Example

```python
from hostinger_api.models.gpuv1_llm_model_variant_pool_group_resource import GPUV1LlmModelVariantPoolGroupResource

# TODO update the JSON string below
json = "{}"
# create an instance of GPUV1LlmModelVariantPoolGroupResource from a JSON string
gpuv1_llm_model_variant_pool_group_resource_instance = GPUV1LlmModelVariantPoolGroupResource.from_json(json)
# print the JSON string representation of the object
print(GPUV1LlmModelVariantPoolGroupResource.to_json())

# convert the object into a dict
gpuv1_llm_model_variant_pool_group_resource_dict = gpuv1_llm_model_variant_pool_group_resource_instance.to_dict()
# create an instance of GPUV1LlmModelVariantPoolGroupResource from a dict
gpuv1_llm_model_variant_pool_group_resource_from_dict = GPUV1LlmModelVariantPoolGroupResource.from_dict(gpuv1_llm_model_variant_pool_group_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


