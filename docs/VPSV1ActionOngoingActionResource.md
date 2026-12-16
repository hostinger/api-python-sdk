# VPSV1ActionOngoingActionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**VPSV1ActionOngoingActionDetailsResource**](VPSV1ActionOngoingActionDetailsResource.md) |  | [optional] 
**actions_lock** | **str** | Whether new actions are blocked (&#x60;locked&#x60;) or can be started (&#x60;unlocked&#x60;) | [optional] 

## Example

```python
from hostinger_api.models.vpsv1_action_ongoing_action_resource import VPSV1ActionOngoingActionResource

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV1ActionOngoingActionResource from a JSON string
vpsv1_action_ongoing_action_resource_instance = VPSV1ActionOngoingActionResource.from_json(json)
# print the JSON string representation of the object
print(VPSV1ActionOngoingActionResource.to_json())

# convert the object into a dict
vpsv1_action_ongoing_action_resource_dict = vpsv1_action_ongoing_action_resource_instance.to_dict()
# create an instance of VPSV1ActionOngoingActionResource from a dict
vpsv1_action_ongoing_action_resource_from_dict = VPSV1ActionOngoingActionResource.from_dict(vpsv1_action_ongoing_action_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


