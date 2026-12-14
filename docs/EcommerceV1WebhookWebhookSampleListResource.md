# EcommerceV1WebhookWebhookSampleListResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**samples** | [**List[EcommerceV1WebhookWebhookEnvelopeResource]**](EcommerceV1WebhookWebhookEnvelopeResource.md) | Unsigned event envelopes shaped like real deliveries, newest first, always with full &#x60;data&#x60;, returned byte for byte as medusa built them. Sample IDs have the &#x60;msg_sample_&#x60; prefix and are not stored. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_webhook_webhook_sample_list_resource import EcommerceV1WebhookWebhookSampleListResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1WebhookWebhookSampleListResource from a JSON string
ecommerce_v1_webhook_webhook_sample_list_resource_instance = EcommerceV1WebhookWebhookSampleListResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1WebhookWebhookSampleListResource.to_json())

# convert the object into a dict
ecommerce_v1_webhook_webhook_sample_list_resource_dict = ecommerce_v1_webhook_webhook_sample_list_resource_instance.to_dict()
# create an instance of EcommerceV1WebhookWebhookSampleListResource from a dict
ecommerce_v1_webhook_webhook_sample_list_resource_from_dict = EcommerceV1WebhookWebhookSampleListResource.from_dict(ecommerce_v1_webhook_webhook_sample_list_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


