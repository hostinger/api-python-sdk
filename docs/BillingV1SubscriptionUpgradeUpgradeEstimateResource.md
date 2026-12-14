# BillingV1SubscriptionUpgradeUpgradeEstimateResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** | Currency code | [optional] 
**subtotal** | **int** | Price of the target plan (exc. VAT), in cents | [optional] 
**discount** | **int** | Discounts, in cents: the upgrade discount, coupons and, for some plans, the credit for the unused time of the current plan | [optional] 
**tax** | **int** | Tax in cents | [optional] 
**total** | **int** | Amount after all discounts, including tax, before credits, in cents | [optional] 
**credits_applied** | **int** | Credits deducted from &#x60;total&#x60;, in cents: the credit for the unused time of the current plan on most plans, plus any credit balance on the account | [optional] 
**amount_due** | **int** | &#x60;total&#x60; minus &#x60;credits_applied&#x60;: the amount charged to the payment method when the upgrade is ordered, in cents | [optional] 

## Example

```python
from hostinger_api.models.billing_v1_subscription_upgrade_upgrade_estimate_resource import BillingV1SubscriptionUpgradeUpgradeEstimateResource

# TODO update the JSON string below
json = "{}"
# create an instance of BillingV1SubscriptionUpgradeUpgradeEstimateResource from a JSON string
billing_v1_subscription_upgrade_upgrade_estimate_resource_instance = BillingV1SubscriptionUpgradeUpgradeEstimateResource.from_json(json)
# print the JSON string representation of the object
print(BillingV1SubscriptionUpgradeUpgradeEstimateResource.to_json())

# convert the object into a dict
billing_v1_subscription_upgrade_upgrade_estimate_resource_dict = billing_v1_subscription_upgrade_upgrade_estimate_resource_instance.to_dict()
# create an instance of BillingV1SubscriptionUpgradeUpgradeEstimateResource from a dict
billing_v1_subscription_upgrade_upgrade_estimate_resource_from_dict = BillingV1SubscriptionUpgradeUpgradeEstimateResource.from_dict(billing_v1_subscription_upgrade_upgrade_estimate_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


