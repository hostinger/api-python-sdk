# ManagedAppsListActionsV1200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[ManagedAppsV1ActionActionResource]**](ManagedAppsV1ActionActionResource.md) | Array of [&#x60;ManagedApps.V1.Action.ActionResource&#x60;](#model/managedappsv1actionactionresource) | [optional] 
**meta** | [**CommonSchemaPaginationMetaSchema**](CommonSchemaPaginationMetaSchema.md) |  | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_list_actions_v1200_response import ManagedAppsListActionsV1200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsListActionsV1200Response from a JSON string
managed_apps_list_actions_v1200_response_instance = ManagedAppsListActionsV1200Response.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsListActionsV1200Response.to_json())

# convert the object into a dict
managed_apps_list_actions_v1200_response_dict = managed_apps_list_actions_v1200_response_instance.to_dict()
# create an instance of ManagedAppsListActionsV1200Response from a dict
managed_apps_list_actions_v1200_response_from_dict = ManagedAppsListActionsV1200Response.from_dict(managed_apps_list_actions_v1200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


