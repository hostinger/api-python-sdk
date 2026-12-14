# EcommerceV1OrderOrderDownloadsLinkResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | The buyer&#39;s download page link. Anyone with it can download the order&#39;s files. | [optional] 
**expires_at** | **datetime** | When the link stops working, one year after it was created. | [optional] 

## Example

```python
from hostinger_api.models.ecommerce_v1_order_order_downloads_link_resource import EcommerceV1OrderOrderDownloadsLinkResource

# TODO update the JSON string below
json = "{}"
# create an instance of EcommerceV1OrderOrderDownloadsLinkResource from a JSON string
ecommerce_v1_order_order_downloads_link_resource_instance = EcommerceV1OrderOrderDownloadsLinkResource.from_json(json)
# print the JSON string representation of the object
print(EcommerceV1OrderOrderDownloadsLinkResource.to_json())

# convert the object into a dict
ecommerce_v1_order_order_downloads_link_resource_dict = ecommerce_v1_order_order_downloads_link_resource_instance.to_dict()
# create an instance of EcommerceV1OrderOrderDownloadsLinkResource from a dict
ecommerce_v1_order_order_downloads_link_resource_from_dict = EcommerceV1OrderOrderDownloadsLinkResource.from_dict(ecommerce_v1_order_order_downloads_link_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


