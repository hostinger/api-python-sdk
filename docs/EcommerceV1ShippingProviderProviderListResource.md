# EcommerceV1ShippingProviderProviderListResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[EcommerceV1ShippingProviderProviderResource]**](EcommerceV1ShippingProviderProviderResource.md) | Providers a rate of this store can use, &#x60;manual&#x60; first. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_provider_provider_list_resource import EcommerceV1ShippingProviderProviderListResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingProviderProviderListResource from a JSON string
ecommerce_v1_shipping_provider_provider_list_resource_instance = EcommerceV1ShippingProviderProviderListResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingProviderProviderListResource.to_json())

# convert the object into a dict
ecommerce_v1_shipping_provider_provider_list_resource_dict = ecommerce_v1_shipping_provider_provider_list_resource_instance.to_dict()
# create an instance of EcommerceV1ShippingProviderProviderListResource from a dict
ecommerce_v1_shipping_provider_provider_list_resource_from_dict = EcommerceV1ShippingProviderProviderListResource.from_dict(ecommerce_v1_shipping_provider_provider_list_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


