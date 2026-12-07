# hostinger_api.BillingPromotionsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**claim_promotion_v1**](BillingPromotionsApi.md#claim_promotion_v1) | **POST** /api/billing/v1/promotions/{promotionCode}/claim | Claim promotion
[**get_claimable_promotion_list_v1**](BillingPromotionsApi.md#get_claimable_promotion_list_v1) | **GET** /api/billing/v1/promotions | Get claimable promotion list


# **claim_promotion_v1**
> BillingV1SubscriptionTrialSubscriptionResource claim_promotion_v1(promotion_code)

Claim promotion

Claims a promotion for the current account and creates a trial subscription.
This creates a real subscription; confirm with the user before calling.

Use a `code` from the [claimable promotion list endpoint](#tag/billing-promotions).
An invalid, expired or fully redeemed code, or one this account has already claimed
as many times as the promotion allows, is rejected with `422`.

The response is the new trial subscription; `trial_ends_at` is when the trial ends.
It then also appears in the [subscription list endpoint](#tag/billing-subscriptions).

Use this endpoint to start a free trial from a promotion.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.billing_v1_subscription_trial_subscription_resource import BillingV1SubscriptionTrialSubscriptionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.BillingPromotionsApi(api_client)
    promotion_code = 'K9OTUCBMLWEE' # str | Promotion code, the `code` of a promotion from the claimable promotion list

    try:
        # Claim promotion
        api_response = api_instance.claim_promotion_v1(promotion_code)
        print("The response of BillingPromotionsApi->claim_promotion_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingPromotionsApi->claim_promotion_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **promotion_code** | **str**| Promotion code, the &#x60;code&#x60; of a promotion from the claimable promotion list | 

### Return type

[**BillingV1SubscriptionTrialSubscriptionResource**](BillingV1SubscriptionTrialSubscriptionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_claimable_promotion_list_v1**
> List[BillingV1PromotionPromotionResource] get_claimable_promotion_list_v1()

Get claimable promotion list

Returns trial promotions the current account can claim right now.
Use the `code` with the [claim promotion endpoint](#tag/billing-promotions).

Returns at most 20 promotions, newest first. Each call checks a limited number of promotions,
so the list can be incomplete, or empty while claimable promotions exist.

Use this endpoint to find free trials available to your account.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.billing_v1_promotion_promotion_resource import BillingV1PromotionPromotionResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.BillingPromotionsApi(api_client)

    try:
        # Get claimable promotion list
        api_response = api_instance.get_claimable_promotion_list_v1()
        print("The response of BillingPromotionsApi->get_claimable_promotion_list_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingPromotionsApi->get_claimable_promotion_list_v1: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[BillingV1PromotionPromotionResource]**](BillingV1PromotionPromotionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

