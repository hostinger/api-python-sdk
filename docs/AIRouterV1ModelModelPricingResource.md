# AIRouterV1ModelModelPricingResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input_cost_per_token** | **str** | Credits (1 credit &#x3D; $0.01) per input token, 10 decimal places | [optional] 
**output_cost_per_token** | **str** | Credits (1 credit &#x3D; $0.01) per output token, 10 decimal places | [optional] 
**cache_read_cost_per_token** | **str** | Credits (1 credit &#x3D; $0.01) per input token read from the cache, 10 decimal places, &#x60;null&#x60; when not priced | [optional] 
**cache_write_cost_per_token** | **str** | Credits (1 credit &#x3D; $0.01) per input token written to the cache, 10 decimal places, &#x60;null&#x60; when not priced | [optional] 
**cache_write_1h_cost_per_token** | **str** | Credits (1 credit &#x3D; $0.01) per input token written to the one-hour cache, 10 decimal places, &#x60;null&#x60; when not priced | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_model_model_pricing_resource import AIRouterV1ModelModelPricingResource

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1ModelModelPricingResource from a JSON string
ai_router_v1_model_model_pricing_resource_instance = AIRouterV1ModelModelPricingResource.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1ModelModelPricingResource.to_json())

# convert the object into a dict
ai_router_v1_model_model_pricing_resource_dict = ai_router_v1_model_model_pricing_resource_instance.to_dict()
# create an instance of AIRouterV1ModelModelPricingResource from a dict
ai_router_v1_model_model_pricing_resource_from_dict = AIRouterV1ModelModelPricingResource.from_dict(ai_router_v1_model_model_pricing_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


