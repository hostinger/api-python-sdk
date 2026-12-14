# EcommerceV1OrderMarkRefundedRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Amount already refunded, in the smallest currency unit. Omit to refund the remaining balance (see the operation description for mixed orders). | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_order_mark_refunded_request import EcommerceV1OrderMarkRefundedRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1OrderMarkRefundedRequest from a JSON string
ecommerce_v1_order_mark_refunded_request_instance = EcommerceV1OrderMarkRefundedRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1OrderMarkRefundedRequest.to_json())

# convert the object into a dict
ecommerce_v1_order_mark_refunded_request_dict = ecommerce_v1_order_mark_refunded_request_instance.to_dict()
# create an instance of EcommerceV1OrderMarkRefundedRequest from a dict
ecommerce_v1_order_mark_refunded_request_from_dict = EcommerceV1OrderMarkRefundedRequest.from_dict(ecommerce_v1_order_mark_refunded_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


