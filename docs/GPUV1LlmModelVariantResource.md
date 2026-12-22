# GPUV1LlmModelVariantResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | LLM model variant ID | [optional] 
**model_tag** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**parameter_count** | **int** |  | [optional] 
**context_length** | **int** | Context window in tokens | [optional] 
**size** | **int** | Model size in bytes | [optional] 
**pool_groups** | [**List[GPUV1LlmModelVariantPoolGroupResource]**](GPUV1LlmModelVariantPoolGroupResource.md) | Array of [&#x60;GPU.V1.LlmModel.VariantPoolGroupResource&#x60;](#model/gpuv1llmmodelvariantpoolgroupresource) | [optional] 

## Example

```python
from hostinger_api.models.gpuv1_llm_model_variant_resource import GPUV1LlmModelVariantResource

# TODO update the JSON string below
json = "{}"
# create an instance of GPUV1LlmModelVariantResource from a JSON string
gpuv1_llm_model_variant_resource_instance = GPUV1LlmModelVariantResource.from_json(json)
# print the JSON string representation of the object
print(GPUV1LlmModelVariantResource.to_json())

# convert the object into a dict
gpuv1_llm_model_variant_resource_dict = gpuv1_llm_model_variant_resource_instance.to_dict()
# create an instance of GPUV1LlmModelVariantResource from a dict
gpuv1_llm_model_variant_resource_from_dict = GPUV1LlmModelVariantResource.from_dict(gpuv1_llm_model_variant_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


