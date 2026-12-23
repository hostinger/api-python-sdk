# ReachV1AutomationsStoreRequest

Create a draft automation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**type** | **str** | What kind of workflow this is. Use &#x60;custom&#x60; to build one from scratch. | 
**segment_uuid** | **str** | Purchase segment the automation starts from. Only accepted for &#x60;ecommerce_second_purchase_nudge&#x60;, &#x60;ecommerce_vip_reward&#x60; and &#x60;ecommerce_win_back_lapsed&#x60;. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_automations_store_request import ReachV1AutomationsStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1AutomationsStoreRequest from a JSON string
reach_v1_automations_store_request_instance = ReachV1AutomationsStoreRequest.from_json(json)
# print the JSON string representation of the object
print(ReachV1AutomationsStoreRequest.to_json())

# convert the object into a dict
reach_v1_automations_store_request_dict = reach_v1_automations_store_request_instance.to_dict()
# create an instance of ReachV1AutomationsStoreRequest from a dict
reach_v1_automations_store_request_from_dict = ReachV1AutomationsStoreRequest.from_dict(reach_v1_automations_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


