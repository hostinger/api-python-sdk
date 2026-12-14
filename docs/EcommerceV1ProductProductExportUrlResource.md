# EcommerceV1ProductProductExportUrlResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download_url** | **str** | Downloads the CSV without signing in, until &#x60;expires_at&#x60; and at most 3 times. | [optional] 
**expires_at** | **datetime** | When &#x60;download_url&#x60; stops working, 15 minutes after it was created. | [optional] 
**product_count** | **int** | How many products the file holds, counted when the link was created. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_product_product_export_url_resource import EcommerceV1ProductProductExportUrlResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1ProductProductExportUrlResource from a JSON string
ecommerce_v1_product_product_export_url_resource_instance = EcommerceV1ProductProductExportUrlResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1ProductProductExportUrlResource.to_json())

# convert the object into a dict
ecommerce_v1_product_product_export_url_resource_dict = ecommerce_v1_product_product_export_url_resource_instance.to_dict()
# create an instance of EcommerceV1ProductProductExportUrlResource from a dict
ecommerce_v1_product_product_export_url_resource_from_dict = EcommerceV1ProductProductExportUrlResource.from_dict(ecommerce_v1_product_product_export_url_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


