# EcommerceV1OrderOrderShippingMethodResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The shipping method ID. | [optional] 
**shipping_option_id** | **str** | The ID of the shipping option the method was created from. | [optional] 
**name** | **str** | The shipping option name as the customer selected it, such as &#x60;DPD Home&#x60;. It stays the same when the option is later renamed or deleted. Null for orders whose method was created before the name was recorded; the current option name is not substituted. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_order_order_shipping_method_resource import EcommerceV1OrderOrderShippingMethodResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1OrderOrderShippingMethodResource from a JSON string
ecommerce_v1_order_order_shipping_method_resource_instance = EcommerceV1OrderOrderShippingMethodResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1OrderOrderShippingMethodResource.to_json())

# convert the object into a dict
ecommerce_v1_order_order_shipping_method_resource_dict = ecommerce_v1_order_order_shipping_method_resource_instance.to_dict()
# create an instance of EcommerceV1OrderOrderShippingMethodResource from a dict
ecommerce_v1_order_order_shipping_method_resource_from_dict = EcommerceV1OrderOrderShippingMethodResource.from_dict(ecommerce_v1_order_order_shipping_method_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


