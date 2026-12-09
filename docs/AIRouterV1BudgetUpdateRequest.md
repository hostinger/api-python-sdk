# AIRouterV1BudgetUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**budget_daily** | **float** | Account-wide daily spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 | 
**budget_monthly** | **float** | Account-wide monthly spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1. Must not be below &#x60;budget_daily&#x60; | 

## Example

```python
from hostinger_api.models.ai_router_v1_budget_update_request import AIRouterV1BudgetUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1BudgetUpdateRequest from a JSON string
ai_router_v1_budget_update_request_instance = AIRouterV1BudgetUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1BudgetUpdateRequest.to_json())

# convert the object into a dict
ai_router_v1_budget_update_request_dict = ai_router_v1_budget_update_request_instance.to_dict()
# create an instance of AIRouterV1BudgetUpdateRequest from a dict
ai_router_v1_budget_update_request_from_dict = AIRouterV1BudgetUpdateRequest.from_dict(ai_router_v1_budget_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


