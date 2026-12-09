# AIRouterV1KeyKeyResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | API key ID | [optional] 
**name** | **str** |  | [optional] 
**budget_daily** | **str** | Daily spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited | [optional] 
**budget_monthly** | **str** | Monthly spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited | [optional] 
**blocked_models** | **List[str]** | Model codes this key cannot call | [optional] 
**expires_at** | **datetime** | When the key stops working, &#x60;null&#x60; when it never expires | [optional] 
**is_default** | **bool** | Whether this is the account&#39;s default key | [optional] 
**is_strict_parameter_mode** | **bool** | Whether request parameters the model does not support are stripped before it is called | [optional] 
**masked_api_key** | **str** | Masked key for display, &#x60;null&#x60; when the plaintext key is not stored | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_key_key_resource import AIRouterV1KeyKeyResource

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1KeyKeyResource from a JSON string
ai_router_v1_key_key_resource_instance = AIRouterV1KeyKeyResource.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1KeyKeyResource.to_json())

# convert the object into a dict
ai_router_v1_key_key_resource_dict = ai_router_v1_key_key_resource_instance.to_dict()
# create an instance of AIRouterV1KeyKeyResource from a dict
ai_router_v1_key_key_resource_from_dict = AIRouterV1KeyKeyResource.from_dict(ai_router_v1_key_key_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


