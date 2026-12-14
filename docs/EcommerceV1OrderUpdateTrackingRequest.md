# EcommerceV1OrderUpdateTrackingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tracking** | [**List[EcommerceV1OrderUpdateTrackingRequestTrackingInner]**](EcommerceV1OrderUpdateTrackingRequestTrackingInner.md) | The fulfilment&#39;s complete tracking list. It replaces the current one. | 
**fulfillment_id** | **str** | The fulfilment to update, from the order detail &#x60;fulfillments[].id&#x60;. Omit when the order has exactly one fulfilment that is not canceled. | [optional] 
**notify_customer** | **bool** | Whether to email the customer about the tracking change. Defaults to true. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_order_update_tracking_request import EcommerceV1OrderUpdateTrackingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1OrderUpdateTrackingRequest from a JSON string
ecommerce_v1_order_update_tracking_request_instance = EcommerceV1OrderUpdateTrackingRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1OrderUpdateTrackingRequest.to_json())

# convert the object into a dict
ecommerce_v1_order_update_tracking_request_dict = ecommerce_v1_order_update_tracking_request_instance.to_dict()
# create an instance of EcommerceV1OrderUpdateTrackingRequest from a dict
ecommerce_v1_order_update_tracking_request_from_dict = EcommerceV1OrderUpdateTrackingRequest.from_dict(ecommerce_v1_order_update_tracking_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


