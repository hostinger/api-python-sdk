# EcommerceV1OrderUpdateTrackingRequestTrackingInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tracking_number** | **str** | Carrier tracking number. | 
**url** | **str** | Public tracking URL starting with http:// or https://. Omit it or send null when the carrier has none. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_order_update_tracking_request_tracking_inner import EcommerceV1OrderUpdateTrackingRequestTrackingInner

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1OrderUpdateTrackingRequestTrackingInner from a JSON string
ecommerce_v1_order_update_tracking_request_tracking_inner_instance = EcommerceV1OrderUpdateTrackingRequestTrackingInner.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1OrderUpdateTrackingRequestTrackingInner.to_json())

# convert the object into a dict
ecommerce_v1_order_update_tracking_request_tracking_inner_dict = ecommerce_v1_order_update_tracking_request_tracking_inner_instance.to_dict()
# create an instance of EcommerceV1OrderUpdateTrackingRequestTrackingInner from a dict
ecommerce_v1_order_update_tracking_request_tracking_inner_from_dict = EcommerceV1OrderUpdateTrackingRequestTrackingInner.from_dict(ecommerce_v1_order_update_tracking_request_tracking_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


