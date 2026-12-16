# VPSV1ActionOngoingActionDetailsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Readable action name | [optional] 
**action** | **str** | Action name | [optional] 
**time** | **int** | Estimated total duration of the action in seconds | [optional] 

## Example

```python
from hostinger_api.models.vpsv1_action_ongoing_action_details_resource import VPSV1ActionOngoingActionDetailsResource

# TODO update the JSON string below
json = "{}"
# create an instance of VPSV1ActionOngoingActionDetailsResource from a JSON string
vpsv1_action_ongoing_action_details_resource_instance = VPSV1ActionOngoingActionDetailsResource.from_json(json)
# print the JSON string representation of the object
print(VPSV1ActionOngoingActionDetailsResource.to_json())

# convert the object into a dict
vpsv1_action_ongoing_action_details_resource_dict = vpsv1_action_ongoing_action_details_resource_instance.to_dict()
# create an instance of VPSV1ActionOngoingActionDetailsResource from a dict
vpsv1_action_ongoing_action_details_resource_from_dict = VPSV1ActionOngoingActionDetailsResource.from_dict(vpsv1_action_ongoing_action_details_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


