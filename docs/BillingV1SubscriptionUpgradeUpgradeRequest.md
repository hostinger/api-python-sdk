# BillingV1SubscriptionUpgradeUpgradeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_price_id** | **str** | Price item ID of the target plan, one of the subscription&#39;s &#x60;upgrade_prices&#x60; | 
**quantity** | **int** | Quantity of the target plan. Defaults to 1; it cannot be lower than the current quantity | [optional] 
**payment_method_id** | **int** | Payment method ID, default will be used if not provided | [optional] 
**coupons** | **List[object]** | Discount coupon codes. At most one, and it must be valid for upgrades | [optional] 

## Example

```python
from hostinger_api.models.billing_v1_subscription_upgrade_upgrade_request import BillingV1SubscriptionUpgradeUpgradeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BillingV1SubscriptionUpgradeUpgradeRequest from a JSON string
billing_v1_subscription_upgrade_upgrade_request_instance = BillingV1SubscriptionUpgradeUpgradeRequest.from_json(json)
# print the JSON string representation of the object
print(BillingV1SubscriptionUpgradeUpgradeRequest.to_json())

# convert the object into a dict
billing_v1_subscription_upgrade_upgrade_request_dict = billing_v1_subscription_upgrade_upgrade_request_instance.to_dict()
# create an instance of BillingV1SubscriptionUpgradeUpgradeRequest from a dict
billing_v1_subscription_upgrade_upgrade_request_from_dict = BillingV1SubscriptionUpgradeUpgradeRequest.from_dict(billing_v1_subscription_upgrade_upgrade_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


