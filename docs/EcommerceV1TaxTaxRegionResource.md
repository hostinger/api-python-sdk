# EcommerceV1TaxTaxRegionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The tax region ID. | [optional] 
**name** | **str** | The region name the store owner sees. | [optional] 
**countries** | [**List[EcommerceV1TaxTaxRegionCountryResource]**](EcommerceV1TaxTaxRegionCountryResource.md) | The countries in the region. | [optional] 
**tax_rates** | [**List[EcommerceV1TaxTaxRateResource]**](EcommerceV1TaxTaxRateResource.md) | The rate charged in the region. Empty when no rate is set, so its shoppers pay no tax. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_tax_tax_region_resource import EcommerceV1TaxTaxRegionResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1TaxTaxRegionResource from a JSON string
ecommerce_v1_tax_tax_region_resource_instance = EcommerceV1TaxTaxRegionResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1TaxTaxRegionResource.to_json())

# convert the object into a dict
ecommerce_v1_tax_tax_region_resource_dict = ecommerce_v1_tax_tax_region_resource_instance.to_dict()
# create an instance of EcommerceV1TaxTaxRegionResource from a dict
ecommerce_v1_tax_tax_region_resource_from_dict = EcommerceV1TaxTaxRegionResource.from_dict(ecommerce_v1_tax_tax_region_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


