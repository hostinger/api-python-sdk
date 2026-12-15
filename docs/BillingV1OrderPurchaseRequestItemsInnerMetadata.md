# BillingV1OrderPurchaseRequestItemsInnerMetadata

Item details the product needs to be ordered

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | Domain name, required for domain registration items | [optional] 

## Example

```python
from hostinger_api.models.billing_v1_order_purchase_request_items_inner_metadata import BillingV1OrderPurchaseRequestItemsInnerMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of BillingV1OrderPurchaseRequestItemsInnerMetadata from a JSON string
billing_v1_order_purchase_request_items_inner_metadata_instance = BillingV1OrderPurchaseRequestItemsInnerMetadata.from_json(json)
# print the JSON string representation of the object
print(BillingV1OrderPurchaseRequestItemsInnerMetadata.to_json())

# convert the object into a dict
billing_v1_order_purchase_request_items_inner_metadata_dict = billing_v1_order_purchase_request_items_inner_metadata_instance.to_dict()
# create an instance of BillingV1OrderPurchaseRequestItemsInnerMetadata from a dict
billing_v1_order_purchase_request_items_inner_metadata_from_dict = BillingV1OrderPurchaseRequestItemsInnerMetadata.from_dict(billing_v1_order_purchase_request_items_inner_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


