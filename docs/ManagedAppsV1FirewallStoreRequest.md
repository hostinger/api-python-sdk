# ManagedAppsV1FirewallStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name to recognise the firewall by: letters, digits, spaces and _ . @ - | 

## Example

```python
from hostinger_api.models.managed_apps_v1_firewall_store_request import ManagedAppsV1FirewallStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1FirewallStoreRequest from a JSON string
managed_apps_v1_firewall_store_request_instance = ManagedAppsV1FirewallStoreRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1FirewallStoreRequest.to_json())

# convert the object into a dict
managed_apps_v1_firewall_store_request_dict = managed_apps_v1_firewall_store_request_instance.to_dict()
# create an instance of ManagedAppsV1FirewallStoreRequest from a dict
managed_apps_v1_firewall_store_request_from_dict = ManagedAppsV1FirewallStoreRequest.from_dict(managed_apps_v1_firewall_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


