# ReachV1AutomationsStepsUpdateRequest

Change the value or configuration of an automation step. Send at least one field.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | The concrete trigger, action, decision or delay this step performs. It must keep the step type: a trigger stays a trigger. | [optional] 
**step_config** | **object** | Configuration keys to change, returned as &#x60;config&#x60; when you list the steps. It is merged into the current configuration (see the operation for the &#x60;decision&#x60; keys that replace each other), unless &#x60;value&#x60; changes too, which replaces the whole configuration. The shape depends on the step value: see the add automation step operation for examples, and list the automation steps to see the current configuration. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_automations_steps_update_request import ReachV1AutomationsStepsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1AutomationsStepsUpdateRequest from a JSON string
reach_v1_automations_steps_update_request_instance = ReachV1AutomationsStepsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ReachV1AutomationsStepsUpdateRequest.to_json())

# convert the object into a dict
reach_v1_automations_steps_update_request_dict = reach_v1_automations_steps_update_request_instance.to_dict()
# create an instance of ReachV1AutomationsStepsUpdateRequest from a dict
reach_v1_automations_steps_update_request_from_dict = ReachV1AutomationsStepsUpdateRequest.from_dict(reach_v1_automations_steps_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


