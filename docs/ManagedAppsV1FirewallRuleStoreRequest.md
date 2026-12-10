# ManagedAppsV1FirewallRuleStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **str** | SSH, HTTP, HTTPS, MySQL and PostgreSQL are stored by name with their port and applied as TCP | 
**port** | **str** | &#x60;any&#x60;, a port (&#x60;22&#x60;) or a range (&#x60;1000:2000&#x60;). Required for TCP and UDP; for SSH, HTTP, HTTPS, MySQL and PostgreSQL leave it out or send their port; for other protocols leave it out or send &#x60;any&#x60; | [optional] 
**source** | **str** |  | 
**source_detail** | **str** | IPv4 or IPv6 address or CIDR, required when &#x60;source&#x60; is &#x60;custom&#x60;; ICMP takes IPv4 only, ICMPv6 IPv6 only | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_firewall_rule_store_request import ManagedAppsV1FirewallRuleStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1FirewallRuleStoreRequest from a JSON string
managed_apps_v1_firewall_rule_store_request_instance = ManagedAppsV1FirewallRuleStoreRequest.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1FirewallRuleStoreRequest.to_json())

# convert the object into a dict
managed_apps_v1_firewall_rule_store_request_dict = managed_apps_v1_firewall_rule_store_request_instance.to_dict()
# create an instance of ManagedAppsV1FirewallRuleStoreRequest from a dict
managed_apps_v1_firewall_rule_store_request_from_dict = ManagedAppsV1FirewallRuleStoreRequest.from_dict(managed_apps_v1_firewall_rule_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


