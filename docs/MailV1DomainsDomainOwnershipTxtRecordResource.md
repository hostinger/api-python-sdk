# MailV1DomainsDomainOwnershipTxtRecordResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Record name (host) | [optional] 
**value** | **str** | Record value | [optional] 
**ttl** | **int** | Record TTL in seconds | [optional] 

## Example

```python
from hostinger_api.models.mail_v1_domains_domain_ownership_txt_record_resource import MailV1DomainsDomainOwnershipTxtRecordResource

# TODO update the JSON string below
json = "{}"
# create an instance of MailV1DomainsDomainOwnershipTxtRecordResource from a JSON string
mail_v1_domains_domain_ownership_txt_record_resource_instance = MailV1DomainsDomainOwnershipTxtRecordResource.from_json(json)
# print the JSON string representation of the object
print(MailV1DomainsDomainOwnershipTxtRecordResource.to_json())

# convert the object into a dict
mail_v1_domains_domain_ownership_txt_record_resource_dict = mail_v1_domains_domain_ownership_txt_record_resource_instance.to_dict()
# create an instance of MailV1DomainsDomainOwnershipTxtRecordResource from a dict
mail_v1_domains_domain_ownership_txt_record_resource_from_dict = MailV1DomainsDomainOwnershipTxtRecordResource.from_dict(mail_v1_domains_domain_ownership_txt_record_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


