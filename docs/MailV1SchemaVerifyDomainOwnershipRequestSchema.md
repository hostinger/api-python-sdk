# MailV1SchemaVerifyDomainOwnershipRequestSchema


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | Domain to verify ownership of. A subdomain is resolved to its registrable domain. | 

## Example

```python
from hostinger_api.models.mail_v1_schema_verify_domain_ownership_request_schema import MailV1SchemaVerifyDomainOwnershipRequestSchema

# TODO update the JSON string below
json = "{}"
# create an instance of MailV1SchemaVerifyDomainOwnershipRequestSchema from a JSON string
mail_v1_schema_verify_domain_ownership_request_schema_instance = MailV1SchemaVerifyDomainOwnershipRequestSchema.from_json(json)
# print the JSON string representation of the object
print(MailV1SchemaVerifyDomainOwnershipRequestSchema.to_json())

# convert the object into a dict
mail_v1_schema_verify_domain_ownership_request_schema_dict = mail_v1_schema_verify_domain_ownership_request_schema_instance.to_dict()
# create an instance of MailV1SchemaVerifyDomainOwnershipRequestSchema from a dict
mail_v1_schema_verify_domain_ownership_request_schema_from_dict = MailV1SchemaVerifyDomainOwnershipRequestSchema.from_dict(mail_v1_schema_verify_domain_ownership_request_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


