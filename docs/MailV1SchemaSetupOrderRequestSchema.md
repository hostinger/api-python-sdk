# MailV1SchemaSetupOrderRequestSchema


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | Domain to attach to the order. Mailboxes of the order get addresses on this domain. | 

## Example

```python
from hostinger_api.models.mail_v1_schema_setup_order_request_schema import MailV1SchemaSetupOrderRequestSchema

# TODO update the JSON string below
json = "{}"
# create an instance of MailV1SchemaSetupOrderRequestSchema from a JSON string
mail_v1_schema_setup_order_request_schema_instance = MailV1SchemaSetupOrderRequestSchema.from_json(json)
# print the JSON string representation of the object
print(MailV1SchemaSetupOrderRequestSchema.to_json())

# convert the object into a dict
mail_v1_schema_setup_order_request_schema_dict = mail_v1_schema_setup_order_request_schema_instance.to_dict()
# create an instance of MailV1SchemaSetupOrderRequestSchema from a dict
mail_v1_schema_setup_order_request_schema_from_dict = MailV1SchemaSetupOrderRequestSchema.from_dict(mail_v1_schema_setup_order_request_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


