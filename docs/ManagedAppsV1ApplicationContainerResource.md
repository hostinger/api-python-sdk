# ManagedAppsV1ApplicationContainerResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **str** | Docker Compose service the container runs | [optional] 
**state** | **str** | Docker container state, such as &#x60;running&#x60;, &#x60;restarting&#x60;, &#x60;exited&#x60; or &#x60;created&#x60; | [optional] 
**health** | **str** | Docker health check result, such as &#x60;starting&#x60;, &#x60;healthy&#x60; or &#x60;unhealthy&#x60;; null when the service has no health check | [optional] 
**is_main** | **bool** | Whether this is the app&#39;s main service, the one that decides whether the app is ready | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_application_container_resource import ManagedAppsV1ApplicationContainerResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1ApplicationContainerResource from a JSON string
managed_apps_v1_application_container_resource_instance = ManagedAppsV1ApplicationContainerResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1ApplicationContainerResource.to_json())

# convert the object into a dict
managed_apps_v1_application_container_resource_dict = managed_apps_v1_application_container_resource_instance.to_dict()
# create an instance of ManagedAppsV1ApplicationContainerResource from a dict
managed_apps_v1_application_container_resource_from_dict = ManagedAppsV1ApplicationContainerResource.from_dict(managed_apps_v1_application_container_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


