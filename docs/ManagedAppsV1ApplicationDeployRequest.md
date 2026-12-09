# ManagedAppsV1ApplicationDeployRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**environment** | **str** | .env of the app, one KEY&#x3D;value per line. A setting the catalog generates, such as an access key or the time zone, gets a value when it is left out; a required setting without a value is refused. For n8n, N8N_INSTANCE_OWNER_EMAIL and N8N_INSTANCE_OWNER_PASSWORD set the owner account: the password is stored only as a hash, and both settings are removed once the app runs | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_deploy_request import ManagedAppsV1ApplicationDeployRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationDeployRequest from a JSON string
managed_apps_v1_application_deploy_request_instance = ManagedAppsV1ApplicationDeployRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationDeployRequest.to_json())

# convert the object into a dict
managed_apps_v1_application_deploy_request_dict = managed_apps_v1_application_deploy_request_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationDeployRequest from a dict
managed_apps_v1_application_deploy_request_from_dict = ManagedAppsV1ApplicationDeployRequest.from_dict(managed_apps_v1_application_deploy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


