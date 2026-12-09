# AIRouterV1BudgetBudgetResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**budget_daily** | **str** | Account-wide daily spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited | [optional] 
**budget_monthly** | **str** | Account-wide monthly spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited | [optional] 

## Example

```python
from hostinger_api.models.ai_router_v1_budget_budget_resource import AIRouterV1BudgetBudgetResource

# TODO update the JSON string below
json = "{}"
# create an instance of AIRouterV1BudgetBudgetResource from a JSON string
ai_router_v1_budget_budget_resource_instance = AIRouterV1BudgetBudgetResource.from_json(json)
# print the JSON string representation of the object
print(AIRouterV1BudgetBudgetResource.to_json())

# convert the object into a dict
ai_router_v1_budget_budget_resource_dict = ai_router_v1_budget_budget_resource_instance.to_dict()
# create an instance of AIRouterV1BudgetBudgetResource from a dict
ai_router_v1_budget_budget_resource_from_dict = AIRouterV1BudgetBudgetResource.from_dict(ai_router_v1_budget_budget_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


