# GPUV1LlmInstanceStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**llm_model_variant_id** | **int** | LLM model variant ID from the LLM model variant list | 
**pool_group_id** | **int** | GPU pool group ID from the &#x60;pool_groups&#x60; of the selected variant | 
**name** | **str** | Instance name, unique among your instances. Letters, numbers, dashes and underscores only | 
**public_keys** | **List[str]** | SSH public keys to add to the instance | [optional] 

## Example

```python
from hostinger_api.models.gpuv1_llm_instance_store_request import GPUV1LlmInstanceStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GPUV1LlmInstanceStoreRequest from a JSON string
gpuv1_llm_instance_store_request_instance = GPUV1LlmInstanceStoreRequest.from_json(json)
# print the JSON string representation of the object
print(GPUV1LlmInstanceStoreRequest.to_json())

# convert the object into a dict
gpuv1_llm_instance_store_request_dict = gpuv1_llm_instance_store_request_instance.to_dict()
# create an instance of GPUV1LlmInstanceStoreRequest from a dict
gpuv1_llm_instance_store_request_from_dict = GPUV1LlmInstanceStoreRequest.from_dict(gpuv1_llm_instance_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


