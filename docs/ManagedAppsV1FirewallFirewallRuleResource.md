# ManagedAppsV1FirewallFirewallRuleResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Firewall rule ID | [optional] 
**action** | **str** | Only allow rules exist | [optional] 
**protocol** | **str** | Protocol as sent; SSH, HTTP, HTTPS, MySQL and PostgreSQL come back by name with their port | [optional] 
**port** | **str** | &#x60;any&#x60;, a port or a port range | [optional] 
**source** | **str** |  | [optional] 
**source_detail** | **str** | &#x60;any&#x60;, or the IP address or CIDR | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_firewall_firewall_rule_resource import ManagedAppsV1FirewallFirewallRuleResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1FirewallFirewallRuleResource from a JSON string
managed_apps_v1_firewall_firewall_rule_resource_instance = ManagedAppsV1FirewallFirewallRuleResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1FirewallFirewallRuleResource.to_json())

# convert the object into a dict
managed_apps_v1_firewall_firewall_rule_resource_dict = managed_apps_v1_firewall_firewall_rule_resource_instance.to_dict()
# create an instance of ManagedAppsV1FirewallFirewallRuleResource from a dict
managed_apps_v1_firewall_firewall_rule_resource_from_dict = ManagedAppsV1FirewallFirewallRuleResource.from_dict(managed_apps_v1_firewall_firewall_rule_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


