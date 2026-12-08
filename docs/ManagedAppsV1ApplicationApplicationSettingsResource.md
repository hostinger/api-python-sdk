# ManagedAppsV1ApplicationApplicationSettingsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_name** | **str** | Docker Compose project name of the installed app | [optional] 
**content** | **str** | docker-compose.yaml of the app | [optional] 
**environment** | **str** | Current .env of the app; secret values come back as &#x60;__REDACTED__&#x60; | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_application_settings_resource import ManagedAppsV1ApplicationApplicationSettingsResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationApplicationSettingsResource from a JSON string
managed_apps_v1_application_application_settings_resource_instance = ManagedAppsV1ApplicationApplicationSettingsResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationApplicationSettingsResource.to_json())

# convert the object into a dict
managed_apps_v1_application_application_settings_resource_dict = managed_apps_v1_application_application_settings_resource_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationApplicationSettingsResource from a dict
managed_apps_v1_application_application_settings_resource_from_dict = ManagedAppsV1ApplicationApplicationSettingsResource.from_dict(managed_apps_v1_application_application_settings_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


