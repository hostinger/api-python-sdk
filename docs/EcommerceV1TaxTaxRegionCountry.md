# EcommerceV1TaxTaxRegionCountry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** | Lowercase ISO 3166-1 alpha-2 code from the tax region countries list. | 
**provinces** | **List[str]** | Province codes the region covers, from the tax region countries list. Send [] when the country has none. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_tax_tax_region_country import EcommerceV1TaxTaxRegionCountry

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1TaxTaxRegionCountry from a JSON string
ecommerce_v1_tax_tax_region_country_instance = EcommerceV1TaxTaxRegionCountry.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1TaxTaxRegionCountry.to_json())

# convert the object into a dict
ecommerce_v1_tax_tax_region_country_dict = ecommerce_v1_tax_tax_region_country_instance.to_dict()
# create an instance of EcommerceV1TaxTaxRegionCountry from a dict
ecommerce_v1_tax_tax_region_country_from_dict = EcommerceV1TaxTaxRegionCountry.from_dict(ecommerce_v1_tax_tax_region_country_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


