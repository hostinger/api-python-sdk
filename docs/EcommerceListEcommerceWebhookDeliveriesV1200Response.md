# EcommerceListEcommerceWebhookDeliveriesV1200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[EcommerceV1WebhookWebhookDeliveryResource]**](EcommerceV1WebhookWebhookDeliveryResource.md) | Array of [&#x60;Ecommerce.V1.Webhook.WebhookDeliveryResource&#x60;](#model/ecommercev1webhookwebhookdeliveryresource) | [optional] 
**meta** | [**CommonSchemaPaginationMetaSchema**](CommonSchemaPaginationMetaSchema.md) |  | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_list_ecommerce_webhook_deliveries_v1200_response import EcommerceListEcommerceWebhookDeliveriesV1200Response

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceListEcommerceWebhookDeliveriesV1200Response from a JSON string
ecommerce_list_ecommerce_webhook_deliveries_v1200_response_instance = EcommerceListEcommerceWebhookDeliveriesV1200Response.from_json(json)
# print the JSON string representation of the object
print(EcommerceListEcommerceWebhookDeliveriesV1200Response.to_json())

# convert the object into a dict
ecommerce_list_ecommerce_webhook_deliveries_v1200_response_dict = ecommerce_list_ecommerce_webhook_deliveries_v1200_response_instance.to_dict()
# create an instance of EcommerceListEcommerceWebhookDeliveriesV1200Response from a dict
ecommerce_list_ecommerce_webhook_deliveries_v1200_response_from_dict = EcommerceListEcommerceWebhookDeliveriesV1200Response.from_dict(ecommerce_list_ecommerce_webhook_deliveries_v1200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


