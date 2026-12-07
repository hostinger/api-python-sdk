# BillingV1PromotionPromotionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Promotion code to pass to the claim endpoint | [optional] 
**name** | **str** | Promotion name | [optional] 
**type** | **str** |  | [optional] 
**item** | [**BillingV1PromotionPromotionItemResource**](BillingV1PromotionPromotionItemResource.md) |  | [optional] 
**trial_type** | **str** | Kind of trial, set only for &#x60;typed_trial&#x60; promotions; &#x60;null&#x60; otherwise | [optional] 
**trial_duration_days** | **int** | How many days the trial lasts once claimed | [optional] 
**expires_at** | **datetime** | When the promotion stops being claimable | [optional] 

## Example

```python
from hostinger_api.models.billing_v1_promotion_promotion_resource import BillingV1PromotionPromotionResource

# TODO update the JSON string below
json = "{}"
# create an instance of BillingV1PromotionPromotionResource from a JSON string
billing_v1_promotion_promotion_resource_instance = BillingV1PromotionPromotionResource.from_json(json)
# print the JSON string representation of the object
print(BillingV1PromotionPromotionResource.to_json())

# convert the object into a dict
billing_v1_promotion_promotion_resource_dict = billing_v1_promotion_promotion_resource_instance.to_dict()
# create an instance of BillingV1PromotionPromotionResource from a dict
billing_v1_promotion_promotion_resource_from_dict = BillingV1PromotionPromotionResource.from_dict(billing_v1_promotion_promotion_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


