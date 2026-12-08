# ManagedAppsV1CatalogVariableResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | .env variable name | [optional] 
**label** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**type** | **str** |  | [optional] 
**is_input_visible** | **bool** | Whether the user is expected to supply this value at setup | [optional] 
**is_required** | **bool** |  | [optional] 
**role** | **str** | What the variable holds, &#x60;null&#x60; for a variable without a special role | [optional] 
**provider** | **str** | AI provider whose key the variable holds, set only when &#x60;role&#x60; is &#x60;ai_provider_key&#x60;. Currently &#x60;ai-router&#x60;, &#x60;openai&#x60;, &#x60;anthropic&#x60;, &#x60;xai&#x60; or &#x60;gemini&#x60;; more are added as providers ship. | [optional] 
**default** | **str** | Suggested value: generated for this virtual machine, or the catalog default | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_catalog_variable_resource import ManagedAppsV1CatalogVariableResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1CatalogVariableResource from a JSON string
managed_apps_v1_catalog_variable_resource_instance = ManagedAppsV1CatalogVariableResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1CatalogVariableResource.to_json())

# convert the object into a dict
managed_apps_v1_catalog_variable_resource_dict = managed_apps_v1_catalog_variable_resource_instance.to_dict()
# create an instance of ManagedAppsV1CatalogVariableResource from a dict
managed_apps_v1_catalog_variable_resource_from_dict = ManagedAppsV1CatalogVariableResource.from_dict(managed_apps_v1_catalog_variable_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


