# EcommerceV1ShippingZoneZoneResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The shipping zone ID. | [optional] 
**name** | **str** | The zone name. | [optional] 
**currency_code** | **str** | Currency the zone&#39;s rates are charged in. | [optional] 
**countries** | [**List[EcommerceV1ShippingZoneZoneResourceCountriesInner]**](EcommerceV1ShippingZoneZoneResourceCountriesInner.md) | Countries the zone ships to. | [optional] 
**rates** | [**List[EcommerceV1ShippingRateRateResource]**](EcommerceV1ShippingRateRateResource.md) | The zone&#39;s shipping rates, oldest first. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_zone_zone_resource import EcommerceV1ShippingZoneZoneResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingZoneZoneResource from a JSON string
ecommerce_v1_shipping_zone_zone_resource_instance = EcommerceV1ShippingZoneZoneResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingZoneZoneResource.to_json())

# convert the object into a dict
ecommerce_v1_shipping_zone_zone_resource_dict = ecommerce_v1_shipping_zone_zone_resource_instance.to_dict()
# create an instance of EcommerceV1ShippingZoneZoneResource from a dict
ecommerce_v1_shipping_zone_zone_resource_from_dict = EcommerceV1ShippingZoneZoneResource.from_dict(ecommerce_v1_shipping_zone_zone_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


