# EcommerceV1WebhookWebhookEnvelopeResource

A webhook event envelope, as delivered in the request body.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Event ID; equal to the &#x60;webhook-id&#x60; header. Samples use the &#x60;msg_sample_&#x60; prefix. | 
**type** | **str** |  | 
**schema_version** | **str** |  | 
**occurred_at** | **datetime** |  | 
**store_id** | **str** |  | 
**sales_channel_id** | **str** | Order and fulfillment events: the order&#39;s sales channel, or null. | [optional] 
**sales_channel_ids** | **List[str]** | Product events: channels the product is visible on. | [optional] 
**ordering_key** | **str** |  | 
**version** | **str** |  | 
**data** | **Dict[str, object]** | The event object: &#x60;order&#x60;, &#x60;fulfillment&#x60; or &#x60;product&#x60;, keyed by its kind. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_webhook_webhook_envelope_resource import EcommerceV1WebhookWebhookEnvelopeResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1WebhookWebhookEnvelopeResource from a JSON string
ecommerce_v1_webhook_webhook_envelope_resource_instance = EcommerceV1WebhookWebhookEnvelopeResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1WebhookWebhookEnvelopeResource.to_json())

# convert the object into a dict
ecommerce_v1_webhook_webhook_envelope_resource_dict = ecommerce_v1_webhook_webhook_envelope_resource_instance.to_dict()
# create an instance of EcommerceV1WebhookWebhookEnvelopeResource from a dict
ecommerce_v1_webhook_webhook_envelope_resource_from_dict = EcommerceV1WebhookWebhookEnvelopeResource.from_dict(ecommerce_v1_webhook_webhook_envelope_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


