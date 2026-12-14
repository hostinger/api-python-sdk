# EcommerceV1ShippingRateRateResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The shipping rate ID. | [optional] 
**name** | **str** | The rate name shoppers see at checkout. | [optional] 
**amount** | **int** | Price in the smallest currency unit. Null when the provider calculates it at checkout. | [optional] 
**min_subtotal** | **int** | The rate is offered from this cart subtotal (inclusive), in the smallest currency unit. | [optional] 
**max_subtotal** | **int** | The rate is offered below this cart subtotal (exclusive), in the smallest currency unit. | [optional] 
**min_weight** | **int** | The rate is offered from this total cart weight in grams (inclusive). | [optional] 
**max_weight** | **int** | The rate is offered below this total cart weight in grams (exclusive). | [optional] 
**preselected** | **bool** | Whether checkout selects this rate by default. | [optional] 
**managed_by** | **str** | Null for a manual flat rate. Otherwise the provider that delivers the rate, e.g. &#x60;lp-express&#x60;; only providers returned by the shipping providers list can be managed here. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_rate_rate_resource import EcommerceV1ShippingRateRateResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingRateRateResource from a JSON string
ecommerce_v1_shipping_rate_rate_resource_instance = EcommerceV1ShippingRateRateResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingRateRateResource.to_json())

# convert the object into a dict
ecommerce_v1_shipping_rate_rate_resource_dict = ecommerce_v1_shipping_rate_rate_resource_instance.to_dict()
# create an instance of EcommerceV1ShippingRateRateResource from a dict
ecommerce_v1_shipping_rate_rate_resource_from_dict = EcommerceV1ShippingRateRateResource.from_dict(ecommerce_v1_shipping_rate_rate_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


