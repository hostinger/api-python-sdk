# BillingV1SubscriptionSubscriptionUpgradePriceResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_price_id** | **str** | Price item ID of the plan the subscription can be upgraded to | [optional] 
**price** | **int** | Upgrade price in cents, before tax. &#x60;null&#x60; when it is not available; the upgrade estimate endpoint gives the exact amount charged. | [optional] 

## Example

```python
from hostinger_api.models.billing_v1_subscription_subscription_upgrade_price_resource import BillingV1SubscriptionSubscriptionUpgradePriceResource

# TODO update the JSON string below
json = "{}"
# create an instance of BillingV1SubscriptionSubscriptionUpgradePriceResource from a JSON string
billing_v1_subscription_subscription_upgrade_price_resource_instance = BillingV1SubscriptionSubscriptionUpgradePriceResource.from_json(json)
# print the JSON string representation of the object
print(BillingV1SubscriptionSubscriptionUpgradePriceResource.to_json())

# convert the object into a dict
billing_v1_subscription_subscription_upgrade_price_resource_dict = billing_v1_subscription_subscription_upgrade_price_resource_instance.to_dict()
# create an instance of BillingV1SubscriptionSubscriptionUpgradePriceResource from a dict
billing_v1_subscription_subscription_upgrade_price_resource_from_dict = BillingV1SubscriptionSubscriptionUpgradePriceResource.from_dict(billing_v1_subscription_subscription_upgrade_price_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


