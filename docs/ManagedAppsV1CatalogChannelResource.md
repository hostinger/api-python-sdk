# ManagedAppsV1CatalogChannelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** | Messaging channel the bot connects to. Currently &#x60;telegram&#x60; or &#x60;whatsapp&#x60;; more may follow. | [optional] 
**access** | **str** | How you get access to the bot once the channel is connected | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_catalog_channel_resource import ManagedAppsV1CatalogChannelResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1CatalogChannelResource from a JSON string
managed_apps_v1_catalog_channel_resource_instance = ManagedAppsV1CatalogChannelResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1CatalogChannelResource.to_json())

# convert the object into a dict
managed_apps_v1_catalog_channel_resource_dict = managed_apps_v1_catalog_channel_resource_instance.to_dict()
# create an instance of ManagedAppsV1CatalogChannelResource from a dict
managed_apps_v1_catalog_channel_resource_from_dict = ManagedAppsV1CatalogChannelResource.from_dict(managed_apps_v1_catalog_channel_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


