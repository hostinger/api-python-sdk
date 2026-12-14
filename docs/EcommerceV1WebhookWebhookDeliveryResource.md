# EcommerceV1WebhookWebhookDeliveryResource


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

## Example

```python
from hostinger_api.models.ecommerce_v1_webhook_webhook_delivery_resource import EcommerceV1WebhookWebhookDeliveryResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1WebhookWebhookDeliveryResource from a JSON string
ecommerce_v1_webhook_webhook_delivery_resource_instance = EcommerceV1WebhookWebhookDeliveryResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1WebhookWebhookDeliveryResource.to_json())

# convert the object into a dict
ecommerce_v1_webhook_webhook_delivery_resource_dict = ecommerce_v1_webhook_webhook_delivery_resource_instance.to_dict()
# create an instance of EcommerceV1WebhookWebhookDeliveryResource from a dict
ecommerce_v1_webhook_webhook_delivery_resource_from_dict = EcommerceV1WebhookWebhookDeliveryResource.from_dict(ecommerce_v1_webhook_webhook_delivery_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


