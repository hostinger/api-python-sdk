# EcommerceV1ShippingProviderProviderResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Pass as &#x60;provider_id&#x60; when creating or updating a shipping rate. | [optional] 
**name** | **str** | The provider name. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_provider_provider_resource import EcommerceV1ShippingProviderProviderResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingProviderProviderResource from a JSON string
ecommerce_v1_shipping_provider_provider_resource_instance = EcommerceV1ShippingProviderProviderResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingProviderProviderResource.to_json())

# convert the object into a dict
ecommerce_v1_shipping_provider_provider_resource_dict = ecommerce_v1_shipping_provider_provider_resource_instance.to_dict()
# create an instance of EcommerceV1ShippingProviderProviderResource from a dict
ecommerce_v1_shipping_provider_provider_resource_from_dict = EcommerceV1ShippingProviderProviderResource.from_dict(ecommerce_v1_shipping_provider_provider_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


