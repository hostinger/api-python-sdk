# hostinger_api.AIRouterBudgetApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_ai_router_account_budget_v1**](AIRouterBudgetApi.md#get_ai_router_account_budget_v1) | **GET** /api/ai-router/v1/budget | Get AI Router account budget
[**set_ai_router_account_budget_v1**](AIRouterBudgetApi.md#set_ai_router_account_budget_v1) | **PUT** /api/ai-router/v1/budget | Set AI Router account budget


# **get_ai_router_account_budget_v1**
> AIRouterV1BudgetBudgetResource get_ai_router_account_budget_v1()

Get AI Router account budget

Retrieve the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all
API keys together, on top of each key's own caps.

Returns 404 until the account has created its first API key.

Use this endpoint to check how much the account can spend through the AI Router.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_budget_budget_resource import AIRouterV1BudgetBudgetResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterBudgetApi(api_client)

    try:
        # Get AI Router account budget
        api_response = api_instance.get_ai_router_account_budget_v1()
        print("The response of AIRouterBudgetApi->get_ai_router_account_budget_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterBudgetApi->get_ai_router_account_budget_v1: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**AIRouterV1BudgetBudgetResource**](AIRouterV1BudgetBudgetResource.md)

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
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_ai_router_account_budget_v1**
> AIRouterV1BudgetBudgetResource set_ai_router_account_budget_v1(ai_router_v1_budget_update_request)

Set AI Router account budget

Set the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all API
keys together, on top of each key's own caps.

Send both fields every time: this replaces both caps. Send `0` or `null` to make a cap unlimited.
The daily cap must not exceed the monthly cap.

Returns 404 until the account has created its first API key.

Use this endpoint to cap what the whole account can spend through the AI Router.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_budget_budget_resource import AIRouterV1BudgetBudgetResource
from hostinger_api.models.ai_router_v1_budget_update_request import AIRouterV1BudgetUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterBudgetApi(api_client)
    ai_router_v1_budget_update_request = hostinger_api.AIRouterV1BudgetUpdateRequest() # AIRouterV1BudgetUpdateRequest | 

    try:
        # Set AI Router account budget
        api_response = api_instance.set_ai_router_account_budget_v1(ai_router_v1_budget_update_request)
        print("The response of AIRouterBudgetApi->set_ai_router_account_budget_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterBudgetApi->set_ai_router_account_budget_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ai_router_v1_budget_update_request** | [**AIRouterV1BudgetUpdateRequest**](AIRouterV1BudgetUpdateRequest.md)|  | 

### Return type

[**AIRouterV1BudgetBudgetResource**](AIRouterV1BudgetBudgetResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

