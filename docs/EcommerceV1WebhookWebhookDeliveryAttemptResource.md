# EcommerceV1WebhookWebhookDeliveryAttemptResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**attempt_number** | **int** |  | 
**status_code** | **int** | Receiver HTTP status; null without a receiver response. | 
**duration_ms** | **int** |  | 
**response_body** | **str** | First 2048 bytes of the receiver response; null when absent or after payload expiry. | 
**error** | **str** | Null when the receiver answered 2xx; otherwise the failure code. | 
**created_at** | **datetime** |  | 

## Example

```python
from hostinger_api.models.ecommerce_v1_webhook_webhook_delivery_attempt_resource import EcommerceV1WebhookWebhookDeliveryAttemptResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1WebhookWebhookDeliveryAttemptResource from a JSON string
ecommerce_v1_webhook_webhook_delivery_attempt_resource_instance = EcommerceV1WebhookWebhookDeliveryAttemptResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1WebhookWebhookDeliveryAttemptResource.to_json())

# convert the object into a dict
ecommerce_v1_webhook_webhook_delivery_attempt_resource_dict = ecommerce_v1_webhook_webhook_delivery_attempt_resource_instance.to_dict()
# create an instance of EcommerceV1WebhookWebhookDeliveryAttemptResource from a dict
ecommerce_v1_webhook_webhook_delivery_attempt_resource_from_dict = EcommerceV1WebhookWebhookDeliveryAttemptResource.from_dict(ecommerce_v1_webhook_webhook_delivery_attempt_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


