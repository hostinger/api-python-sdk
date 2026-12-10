# ManagedAppsV1FirewallFirewallResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Firewall ID | [optional] 
**name** | **str** | Firewall name | [optional] 
**is_enabled** | **bool** | While any firewall of the virtual machine is enabled, inbound traffic its rules do not allow is dropped | [optional] 
**is_synced** | **bool** | &#x60;false&#x60; while rule changes of an enabled firewall are not applied yet; sync the firewalls to apply them | [optional] 
**rules_count** | **int** |  | [optional] 
**rules** | [**List[ManagedAppsV1FirewallFirewallRuleResource]**](ManagedAppsV1FirewallFirewallRuleResource.md) | Array of [&#x60;ManagedApps.V1.Firewall.FirewallRuleResource&#x60;](#model/managedappsv1firewallfirewallruleresource) | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_firewall_firewall_resource import ManagedAppsV1FirewallFirewallResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1FirewallFirewallResource from a JSON string
managed_apps_v1_firewall_firewall_resource_instance = ManagedAppsV1FirewallFirewallResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1FirewallFirewallResource.to_json())

# convert the object into a dict
managed_apps_v1_firewall_firewall_resource_dict = managed_apps_v1_firewall_firewall_resource_instance.to_dict()
# create an instance of ManagedAppsV1FirewallFirewallResource from a dict
managed_apps_v1_firewall_firewall_resource_from_dict = ManagedAppsV1FirewallFirewallResource.from_dict(managed_apps_v1_firewall_firewall_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


