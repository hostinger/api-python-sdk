# EcommerceV1WebhookSendTestRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Event type of the test event; any catalog type. Defaults to the endpoint&#39;s first subscribed type. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_webhook_send_test_request import EcommerceV1WebhookSendTestRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1WebhookSendTestRequest from a JSON string
ecommerce_v1_webhook_send_test_request_instance = EcommerceV1WebhookSendTestRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1WebhookSendTestRequest.to_json())

# convert the object into a dict
ecommerce_v1_webhook_send_test_request_dict = ecommerce_v1_webhook_send_test_request_instance.to_dict()
# create an instance of EcommerceV1WebhookSendTestRequest from a dict
ecommerce_v1_webhook_send_test_request_from_dict = EcommerceV1WebhookSendTestRequest.from_dict(ecommerce_v1_webhook_send_test_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


