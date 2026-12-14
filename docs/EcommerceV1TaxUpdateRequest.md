# EcommerceV1TaxUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The region name the store owner sees. Omit to keep it. | [optional] 
**countries** | [**List[EcommerceV1TaxTaxRegionCountry]**](EcommerceV1TaxTaxRegionCountry.md) | The full country list for the region. It replaces the saved list, so include every country to keep. | 

## Example

```python
from hostinger_api.models.ecommerce_v1_tax_update_request import EcommerceV1TaxUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1TaxUpdateRequest from a JSON string
ecommerce_v1_tax_update_request_instance = EcommerceV1TaxUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1TaxUpdateRequest.to_json())

# convert the object into a dict
ecommerce_v1_tax_update_request_dict = ecommerce_v1_tax_update_request_instance.to_dict()
# create an instance of EcommerceV1TaxUpdateRequest from a dict
ecommerce_v1_tax_update_request_from_dict = EcommerceV1TaxUpdateRequest.from_dict(ecommerce_v1_tax_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


