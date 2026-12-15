# ReachV1ProfilesDomainsDomainVerificationResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | Registrable domain being verified. | [optional] 
**verifications** | [**List[ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner]**](ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner.md) |  | [optional] 

## Example

```python
from hostinger_api.models.reach_v1_profiles_domains_domain_verification_resource import ReachV1ProfilesDomainsDomainVerificationResource

# TODO update the JSON string below
json = "{}"
# create an instance of ReachV1ProfilesDomainsDomainVerificationResource from a JSON string
reach_v1_profiles_domains_domain_verification_resource_instance = ReachV1ProfilesDomainsDomainVerificationResource.from_json(json)
# print the JSON string representation of the object
print(ReachV1ProfilesDomainsDomainVerificationResource.to_json())

# convert the object into a dict
reach_v1_profiles_domains_domain_verification_resource_dict = reach_v1_profiles_domains_domain_verification_resource_instance.to_dict()
# create an instance of ReachV1ProfilesDomainsDomainVerificationResource from a dict
reach_v1_profiles_domains_domain_verification_resource_from_dict = ReachV1ProfilesDomainsDomainVerificationResource.from_dict(reach_v1_profiles_domains_domain_verification_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


