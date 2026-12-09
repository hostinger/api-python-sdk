# AIRouterV1ModelModelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Model ID | [optional] 
**code** | **str** | Model code to pass as &#x60;model&#x60; in AI Router requests and in a key&#39;s &#x60;blocked_models&#x60; | [optional] 
**name** | **str** |  | [optional] 
**owned_by** | **str** | Model provider | [optional] 
**is_featured** | **bool** | Whether the model is highlighted in the catalog | [optional] 
**labels** | **List[str]** | Display labels, in catalog order | [optional] 
**pricing** | [**AIRouterV1ModelModelPricingResource**](AIRouterV1ModelModelPricingResource.md) |  | [optional] 
**max_input_tokens** | **int** | Most input tokens a request can send | [optional] 
**max_output_tokens** | **int** | Most tokens a response can contain | [optional] 
**context_size** | **int** | Context window in tokens | [optional] 
**expiration_date** | **datetime** | When the model stops being available, &#x60;null&#x60; when no date is set | [optional] 
**supported_parameters** | **List[str]** | Request parameters the model accepts, &#x60;null&#x60; when not declared | [optional] 
**supported_endpoints** | **List[str]** | AI Router endpoints the model can be called through | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_model_model_resource import AIRouterV1ModelModelResource

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1ModelModelResource from a JSON string
ai_router_v1_model_model_resource_instance = AIRouterV1ModelModelResource.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1ModelModelResource.to_json())

# convert the object into a dict
ai_router_v1_model_model_resource_dict = ai_router_v1_model_model_resource_instance.to_dict()
# create an instance of AIRouterV1ModelModelResource from a dict
ai_router_v1_model_model_resource_from_dict = AIRouterV1ModelModelResource.from_dict(ai_router_v1_model_model_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


