# BillingV1SubscriptionUpgradeEstimateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_price_id** | **str** | Price item ID of the target plan, one of the subscription&#39;s &#x60;upgrade_prices&#x60; | 
**quantity** | **int** | Quantity of the target plan. Defaults to 1; it cannot be lower than the current quantity | [optional] 
**coupons** | **List[object]** | Discount coupon codes. At most one, and it must be valid for upgrades | [optional] 

## Example

```python
from hostinger_api.models.billing_v1_subscription_upgrade_estimate_request import BillingV1SubscriptionUpgradeEstimateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BillingV1SubscriptionUpgradeEstimateRequest from a JSON string
billing_v1_subscription_upgrade_estimate_request_instance = BillingV1SubscriptionUpgradeEstimateRequest.from_json(json)
# print the JSON string representation of the object
print(BillingV1SubscriptionUpgradeEstimateRequest.to_json())

# convert the object into a dict
billing_v1_subscription_upgrade_estimate_request_dict = billing_v1_subscription_upgrade_estimate_request_instance.to_dict()
# create an instance of BillingV1SubscriptionUpgradeEstimateRequest from a dict
billing_v1_subscription_upgrade_estimate_request_from_dict = BillingV1SubscriptionUpgradeEstimateRequest.from_dict(billing_v1_subscription_upgrade_estimate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


