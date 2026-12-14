# EcommerceV1WebhookWebhookTestResourceTest

The test result. HTTP 200 means the test ran, not that the receiver accepted it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **str** | Test event ID (&#x60;msg_test_&#x60; prefix); equal to the &#x60;webhook-id&#x60; header. | 
**event_type** | **str** |  | 
**status_code** | **int** | Receiver HTTP status; null without a receiver response. | 
**duration_ms** | **int** |  | 
**response_body** | **str** | First 2048 bytes of the receiver response; null without a receiver response. | 
**error** | **str** | Null only when the receiver answered 2xx. &#x60;receiver_http_&lt;status&gt;&#x60;: the receiver answered with that non-2xx status; &#x60;invocation_http_504&#x60; usually means it did not answer within 10 seconds. Treat an unknown code as a failure. | 
**payload** | **str** | The exact signed request body, as a JSON string. Not stored. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_webhook_webhook_test_resource_test import EcommerceV1WebhookWebhookTestResourceTest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1WebhookWebhookTestResourceTest from a JSON string
ecommerce_v1_webhook_webhook_test_resource_test_instance = EcommerceV1WebhookWebhookTestResourceTest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1WebhookWebhookTestResourceTest.to_json())

# convert the object into a dict
ecommerce_v1_webhook_webhook_test_resource_test_dict = ecommerce_v1_webhook_webhook_test_resource_test_instance.to_dict()
# create an instance of EcommerceV1WebhookWebhookTestResourceTest from a dict
ecommerce_v1_webhook_webhook_test_resource_test_from_dict = EcommerceV1WebhookWebhookTestResourceTest.from_dict(ecommerce_v1_webhook_webhook_test_resource_test_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


