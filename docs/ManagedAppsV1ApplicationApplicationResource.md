# ManagedAppsV1ApplicationApplicationResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_name** | **str** | Docker Compose project name of the installed app | [optional] 
**state** | **str** |  | [optional] 
**application** | [**ManagedAppsV1CatalogCatalogApplicationSummaryResource**](ManagedAppsV1CatalogCatalogApplicationSummaryResource.md) |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_application_resource import ManagedAppsV1ApplicationApplicationResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationApplicationResource from a JSON string
managed_apps_v1_application_application_resource_instance = ManagedAppsV1ApplicationApplicationResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationApplicationResource.to_json())

# convert the object into a dict
managed_apps_v1_application_application_resource_dict = managed_apps_v1_application_application_resource_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationApplicationResource from a dict
managed_apps_v1_application_application_resource_from_dict = ManagedAppsV1ApplicationApplicationResource.from_dict(managed_apps_v1_application_application_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


