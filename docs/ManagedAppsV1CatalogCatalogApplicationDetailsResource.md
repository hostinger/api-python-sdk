# ManagedAppsV1CatalogCatalogApplicationDetailsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Catalog app ID | [optional] 
**name** | **str** |  | [optional] 
**slug** | **str** |  | [optional] 
**category** | **str** |  | [optional] 
**family** | **str** | Product the app belongs to; apps of one family are variants of the same product. Currently &#x60;openclaw&#x60;, &#x60;hermes&#x60;, &#x60;n8n&#x60; or &#x60;paperclip&#x60;; more are added as new apps ship. | [optional] 
**channels** | [**List[ManagedAppsV1CatalogChannelResource]**](ManagedAppsV1CatalogChannelResource.md) | Array of [&#x60;ManagedApps.V1.Catalog.ChannelResource&#x60;](#model/managedappsv1catalogchannelresource) | [optional] 
**login_username** | **str** | Fixed username for signing in to the app, &#x60;null&#x60; when sign-in needs only the login secret | [optional] 
**version** | **str** | Latest version the catalog offers, &#x60;null&#x60; when the app does not publish one | [optional] 
**documentation_url** | **str** |  | [optional] 
**kb_url** | **str** | Hostinger knowledge base article | [optional] 
**is_recommended** | **bool** |  | [optional] 
**variables** | [**List[ManagedAppsV1CatalogVariableResource]**](ManagedAppsV1CatalogVariableResource.md) | Array of [&#x60;ManagedApps.V1.Catalog.VariableResource&#x60;](#model/managedappsv1catalogvariableresource) | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_catalog_catalog_application_details_resource import ManagedAppsV1CatalogCatalogApplicationDetailsResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1CatalogCatalogApplicationDetailsResource from a JSON string
managed_apps_v1_catalog_catalog_application_details_resource_instance = ManagedAppsV1CatalogCatalogApplicationDetailsResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1CatalogCatalogApplicationDetailsResource.to_json())

# convert the object into a dict
managed_apps_v1_catalog_catalog_application_details_resource_dict = managed_apps_v1_catalog_catalog_application_details_resource_instance.to_dict()
# create an instance of ManagedAppsV1CatalogCatalogApplicationDetailsResource from a dict
managed_apps_v1_catalog_catalog_application_details_resource_from_dict = ManagedAppsV1CatalogCatalogApplicationDetailsResource.from_dict(managed_apps_v1_catalog_catalog_application_details_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


