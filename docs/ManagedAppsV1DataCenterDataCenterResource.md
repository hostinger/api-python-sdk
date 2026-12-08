# ManagedAppsV1DataCenterDataCenterResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Data center ID | [optional] 
**code** | **str** | Data center code | [optional] 
**name** | **str** | Data center name | [optional] 
**city** | **str** | Data center location city | [optional] 
**location** | **str** | Data center location country (two letter code) | [optional] 
**continent** | **str** | Data center location continent | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_data_center_data_center_resource import ManagedAppsV1DataCenterDataCenterResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1DataCenterDataCenterResource from a JSON string
managed_apps_v1_data_center_data_center_resource_instance = ManagedAppsV1DataCenterDataCenterResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1DataCenterDataCenterResource.to_json())

# convert the object into a dict
managed_apps_v1_data_center_data_center_resource_dict = managed_apps_v1_data_center_data_center_resource_instance.to_dict()
# create an instance of ManagedAppsV1DataCenterDataCenterResource from a dict
managed_apps_v1_data_center_data_center_resource_from_dict = ManagedAppsV1DataCenterDataCenterResource.from_dict(managed_apps_v1_data_center_data_center_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


