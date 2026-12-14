# EcommerceV1StoreDetailsUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_name** | **str** | Legal company name printed on invoices. | [optional] 
**company_email** | **str** | Store contact email. Order notifications go to it and shoppers see it. | [optional] 
**language** | **str** | Store language: a code as returned (e.g. &#x60;EN&#x60;, &#x60;SA&#x60;) or a lowercase ISO 639-1 code, e.g. &#x60;ar&#x60; (Arabic, saved as &#x60;SA&#x60;). | [optional] 
**company_address** | [**EcommerceV1StoreDetailsUpdateRequestCompanyAddress**](EcommerceV1StoreDetailsUpdateRequestCompanyAddress.md) |  | [optional] 
**invoice_logo_url** | **str** | Logo URL: an https image already on the store CDN. Send null or an empty string to remove the logo. | [optional] 
**measurement_system** | **str** | Unit system for product weights and dimensions. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_store_details_update_request import EcommerceV1StoreDetailsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1StoreDetailsUpdateRequest from a JSON string
ecommerce_v1_store_details_update_request_instance = EcommerceV1StoreDetailsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1StoreDetailsUpdateRequest.to_json())

# convert the object into a dict
ecommerce_v1_store_details_update_request_dict = ecommerce_v1_store_details_update_request_instance.to_dict()
# create an instance of EcommerceV1StoreDetailsUpdateRequest from a dict
ecommerce_v1_store_details_update_request_from_dict = EcommerceV1StoreDetailsUpdateRequest.from_dict(ecommerce_v1_store_details_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


