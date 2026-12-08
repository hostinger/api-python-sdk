# ManagedAppsV1CatalogCatalogApplicationSummaryResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Catalog app ID | [optional] 
**name** | **str** | Catalog app name | [optional] 
**slug** | **str** | Catalog app slug | [optional] 
**version** | **str** | Latest version the catalog offers, &#x60;null&#x60; when the app does not publish one | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_catalog_catalog_application_summary_resource import ManagedAppsV1CatalogCatalogApplicationSummaryResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1CatalogCatalogApplicationSummaryResource from a JSON string
managed_apps_v1_catalog_catalog_application_summary_resource_instance = ManagedAppsV1CatalogCatalogApplicationSummaryResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1CatalogCatalogApplicationSummaryResource.to_json())

# convert the object into a dict
managed_apps_v1_catalog_catalog_application_summary_resource_dict = managed_apps_v1_catalog_catalog_application_summary_resource_instance.to_dict()
# create an instance of ManagedAppsV1CatalogCatalogApplicationSummaryResource from a dict
managed_apps_v1_catalog_catalog_application_summary_resource_from_dict = ManagedAppsV1CatalogCatalogApplicationSummaryResource.from_dict(managed_apps_v1_catalog_catalog_application_summary_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


