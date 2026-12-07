# BillingV1PromotionPromotionItemResource

The plan the trial subscribes you to

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Catalog item ID | [optional] 
**period** | **int** | Billing period of the subscription the trial creates | [optional] 
**period_unit** | **str** | Billing period unit of the subscription the trial creates | [optional] 

## Example

```python
from hostinger_api.models.billing_v1_promotion_promotion_item_resource import BillingV1PromotionPromotionItemResource

# TODO update the JSON string below
json = "{}"
# create an instance of BillingV1PromotionPromotionItemResource from a JSON string
billing_v1_promotion_promotion_item_resource_instance = BillingV1PromotionPromotionItemResource.from_json(json)
# print the JSON string representation of the object
print(BillingV1PromotionPromotionItemResource.to_json())

# convert the object into a dict
billing_v1_promotion_promotion_item_resource_dict = billing_v1_promotion_promotion_item_resource_instance.to_dict()
# create an instance of BillingV1PromotionPromotionItemResource from a dict
billing_v1_promotion_promotion_item_resource_from_dict = BillingV1PromotionPromotionItemResource.from_dict(billing_v1_promotion_promotion_item_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


