# MailV1DomainsDomainOwnershipResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | Registrable domain the ownership check applies to. DNS records must be added to this domain. | [optional] 
**is_verified** | **bool** | Whether the domain is in your account or its ownership has been proven | [optional] 
**txt_record** | [**MailV1DomainsDomainOwnershipTxtRecordResource**](MailV1DomainsDomainOwnershipTxtRecordResource.md) |  | [optional] 
**nameservers** | **List[str]** | Nameservers that prove ownership when the domain is pointed to them, as an alternative to the TXT record. Empty when the domain is verified. | [optional] 

## Example

```python
from hostinger_api.models.mail_v1_domains_domain_ownership_resource import MailV1DomainsDomainOwnershipResource

# TODO update the JSON string below
json = "{}"
# create an instance of MailV1DomainsDomainOwnershipResource from a JSON string
mail_v1_domains_domain_ownership_resource_instance = MailV1DomainsDomainOwnershipResource.from_json(json)
# print the JSON string representation of the object
print(MailV1DomainsDomainOwnershipResource.to_json())

# convert the object into a dict
mail_v1_domains_domain_ownership_resource_dict = mail_v1_domains_domain_ownership_resource_instance.to_dict()
# create an instance of MailV1DomainsDomainOwnershipResource from a dict
mail_v1_domains_domain_ownership_resource_from_dict = MailV1DomainsDomainOwnershipResource.from_dict(mail_v1_domains_domain_ownership_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


