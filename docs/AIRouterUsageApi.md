# hostinger_api.AIRouterUsageApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_ai_router_account_usage_v1**](AIRouterUsageApi.md#get_ai_router_account_usage_v1) | **GET** /api/ai-router/v1/usage | Get AI Router account usage
[**get_ai_router_api_key_usage_v1**](AIRouterUsageApi.md#get_ai_router_api_key_usage_v1) | **GET** /api/ai-router/v1/usage/keys/{keyId} | Get AI Router API key usage


# **get_ai_router_account_usage_v1**
> AIRouterV1UsageUsageStatsResource get_ai_router_account_usage_v1(period=period)

Get AI Router account usage

Retrieve AI Router usage of your whole account over a trailing period: requests, errors, token counts,
average latency and credits charged (1 credit = $0.01). The response holds totals for the period and
hourly or daily buckets, each broken down per model.

Use this endpoint to track spending and traffic across all of your API keys.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_usage_usage_stats_resource import AIRouterV1UsageUsageStatsResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterUsageApi(api_client)
    period = 24h # str | Trailing time range ending now: `1h` or `24h` (hourly buckets), `7d` or `30d` (daily buckets) (optional) (default to 24h)

    try:
        # Get AI Router account usage
        api_response = api_instance.get_ai_router_account_usage_v1(period=period)
        print("The response of AIRouterUsageApi->get_ai_router_account_usage_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterUsageApi->get_ai_router_account_usage_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **period** | **str**| Trailing time range ending now: &#x60;1h&#x60; or &#x60;24h&#x60; (hourly buckets), &#x60;7d&#x60; or &#x60;30d&#x60; (daily buckets) | [optional] [default to 24h]

### Return type

[**AIRouterV1UsageUsageStatsResource**](AIRouterV1UsageUsageStatsResource.md)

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
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ai_router_api_key_usage_v1**
> AIRouterV1UsageUsageStatsResource get_ai_router_api_key_usage_v1(key_id, period=period)

Get AI Router API key usage

Retrieve AI Router usage of a specified API key over a trailing period: requests, errors, token counts,
average latency and credits charged (1 credit = $0.01). The response holds totals for the period and
hourly or daily buckets, each broken down per model.

Use this endpoint to see what a single application or teammate spends through its key.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_usage_usage_stats_resource import AIRouterV1UsageUsageStatsResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterUsageApi(api_client)
    key_id = 42 # int | AI Router API key ID
    period = 24h # str | Trailing time range ending now: `1h` or `24h` (hourly buckets), `7d` or `30d` (daily buckets) (optional) (default to 24h)

    try:
        # Get AI Router API key usage
        api_response = api_instance.get_ai_router_api_key_usage_v1(key_id, period=period)
        print("The response of AIRouterUsageApi->get_ai_router_api_key_usage_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterUsageApi->get_ai_router_api_key_usage_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key_id** | **int**| AI Router API key ID | 
 **period** | **str**| Trailing time range ending now: &#x60;1h&#x60; or &#x60;24h&#x60; (hourly buckets), &#x60;7d&#x60; or &#x60;30d&#x60; (daily buckets) | [optional] [default to 24h]

### Return type

[**AIRouterV1UsageUsageStatsResource**](AIRouterV1UsageUsageStatsResource.md)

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
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

