# ManagedAppsV1ActionActionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Action ID | [optional] 
**virtual_machine_id** | **str** | Virtual machine ID | [optional] 
**action** | **str** | What the action does, such as &#x60;virtual_machine_restart&#x60; or &#x60;docker_compose_restart&#x60; | [optional] 
**state** | **str** | &#x60;success&#x60; and &#x60;error&#x60; are final; the other states mean the action is queued or running | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ActionActionResource from a JSON string
managed_apps_v1_action_action_resource_instance = ManagedAppsV1ActionActionResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ActionActionResource.to_json())

# convert the object into a dict
managed_apps_v1_action_action_resource_dict = managed_apps_v1_action_action_resource_instance.to_dict()
# create an instance of ManagedAppsV1ActionActionResource from a dict
managed_apps_v1_action_action_resource_from_dict = ManagedAppsV1ActionActionResource.from_dict(managed_apps_v1_action_action_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


