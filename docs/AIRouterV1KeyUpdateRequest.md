# AIRouterV1KeyUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**budget_daily** | **float** | Daily spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 | [optional] 
**budget_monthly** | **float** | Monthly spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1. Must not be below &#x60;budget_daily&#x60; | [optional] 
**blocked_models** | **List[str]** | Model codes this key cannot call, from the AI Router model catalog. Replaces the current list; &#x60;null&#x60; clears it | [optional] 
**expires_at** | **datetime** | When the key stops working, in the future and no later than 2038-01-19T03:14:07Z. &#x60;null&#x60; means it never expires | [optional] 
**is_default** | **bool** | &#x60;true&#x60; makes this the account&#39;s default key and unsets the previous one; &#x60;false&#x60; on the current default key leaves the account without one | [optional] 
**is_strict_parameter_mode** | **bool** | Strip request parameters the model does not support before it is called | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_key_update_request import AIRouterV1KeyUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1KeyUpdateRequest from a JSON string
ai_router_v1_key_update_request_instance = AIRouterV1KeyUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1KeyUpdateRequest.to_json())

# convert the object into a dict
ai_router_v1_key_update_request_dict = ai_router_v1_key_update_request_instance.to_dict()
# create an instance of AIRouterV1KeyUpdateRequest from a dict
ai_router_v1_key_update_request_from_dict = AIRouterV1KeyUpdateRequest.from_dict(ai_router_v1_key_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


