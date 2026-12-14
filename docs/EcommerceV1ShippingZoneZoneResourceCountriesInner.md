# EcommerceV1ShippingZoneZoneResourceCountriesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** | ISO 3166-1 alpha-2 country code. | [optional] 
**provinces** | **List[str]** | ISO 3166-2 province codes covered; empty for a country without provinces. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_shipping_zone_zone_resource_countries_inner import EcommerceV1ShippingZoneZoneResourceCountriesInner

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ShippingZoneZoneResourceCountriesInner from a JSON string
ecommerce_v1_shipping_zone_zone_resource_countries_inner_instance = EcommerceV1ShippingZoneZoneResourceCountriesInner.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ShippingZoneZoneResourceCountriesInner.to_json())

# convert the object into a dict
ecommerce_v1_shipping_zone_zone_resource_countries_inner_dict = ecommerce_v1_shipping_zone_zone_resource_countries_inner_instance.to_dict()
# create an instance of EcommerceV1ShippingZoneZoneResourceCountriesInner from a dict
ecommerce_v1_shipping_zone_zone_resource_countries_inner_from_dict = EcommerceV1ShippingZoneZoneResourceCountriesInner.from_dict(ecommerce_v1_shipping_zone_zone_resource_countries_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


