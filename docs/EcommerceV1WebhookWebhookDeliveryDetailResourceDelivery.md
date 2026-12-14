# EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery

The delivery with every attempt in order, first attempt first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**endpoint_id** | **str** |  | 
**event_id** | **str** | Event ID; equal to the &#x60;webhook-id&#x60; header and the envelope &#x60;id&#x60;. | 
**event_type** | **str** |  | 
**event_occurred_at** | **datetime** |  | 
**truncated** | **bool** | True when the delivered body was a pointer to the frozen payload; read the full payload with the event payload operation. | 
**payload_expires_at** | **datetime** | After this time the payload and response snippets are cleared; audit metadata remains. | 
**status** | **str** |  | 
**attempt_count** | **int** |  | 
**next_attempt_at** | **datetime** | When the next attempt is due; null unless pending or retrying. | 
**last_error** | **str** | Latest attempt failure code, or &#x60;retry_window_exhausted&#x60;; null before any failure and after success. &#x60;receiver_http_&lt;status&gt;&#x60;: the receiver answered with that non-2xx status. | 
**cancellation_reason** | **str** | Why the delivery stopped without being sent; a local decision, not a receiver failure. | 
**cancelled_at** | **datetime** |  | 
**completed_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**attempts** | [**List[EcommerceV1WebhookWebhookDeliveryAttemptResource]**](EcommerceV1WebhookWebhookDeliveryAttemptResource.md) |  | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_webhook_webhook_delivery_detail_resource_delivery import EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery from a JSON string
ecommerce_v1_webhook_webhook_delivery_detail_resource_delivery_instance = EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery.to_json())

# convert the object into a dict
ecommerce_v1_webhook_webhook_delivery_detail_resource_delivery_dict = ecommerce_v1_webhook_webhook_delivery_detail_resource_delivery_instance.to_dict()
# create an instance of EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery from a dict
ecommerce_v1_webhook_webhook_delivery_detail_resource_delivery_from_dict = EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery.from_dict(ecommerce_v1_webhook_webhook_delivery_detail_resource_delivery_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


