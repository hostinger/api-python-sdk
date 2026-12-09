# hostinger_api.AIRouterModelsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_ai_router_models_v1**](AIRouterModelsApi.md#get_ai_router_models_v1) | **GET** /api/ai-router/v1/models | Get AI Router models


# **get_ai_router_models_v1**
> List[AIRouterV1ModelModelResource] get_ai_router_models_v1()

Get AI Router models

Retrieve the models available through the AI Router, with their context size, token limits, supported
endpoints and parameters, and per-token prices in credits (1 credit = $0.01).

Use this endpoint to pick a model code to call, or to list in an API key's `blocked_models`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ai_router_v1_model_model_resource import AIRouterV1ModelModelResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.AIRouterModelsApi(api_client)

    try:
        # Get AI Router models
        api_response = api_instance.get_ai_router_models_v1()
        print("The response of AIRouterModelsApi->get_ai_router_models_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AIRouterModelsApi->get_ai_router_models_v1: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[AIRouterV1ModelModelResource]**](AIRouterV1ModelModelResource.md)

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

