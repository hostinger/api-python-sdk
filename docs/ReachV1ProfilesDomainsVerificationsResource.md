# ReachV1ProfilesDomainsVerificationsResource

Domain ownership verifications of the account, grouped by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pending** | [**List[ReachV1ProfilesDomainsDomainVerificationResource]**](ReachV1ProfilesDomainsDomainVerificationResource.md) | Domains waiting for the customer to add the verification record. | [optional] 
**verified** | [**List[ReachV1ProfilesDomainsDomainVerificationResource]**](ReachV1ProfilesDomainsDomainVerificationResource.md) | Domains whose ownership is verified. Connect them again to finish connecting. | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_verifications_resource import ReachV1ProfilesDomainsVerificationsResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsVerificationsResource from a JSON string
reach_v1_profiles_domains_verifications_resource_instance = ReachV1ProfilesDomainsVerificationsResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsVerificationsResource.to_json())

# convert the object into a dict
reach_v1_profiles_domains_verifications_resource_dict = reach_v1_profiles_domains_verifications_resource_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsVerificationsResource from a dict
reach_v1_profiles_domains_verifications_resource_from_dict = ReachV1ProfilesDomainsVerificationsResource.from_dict(reach_v1_profiles_domains_verifications_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


