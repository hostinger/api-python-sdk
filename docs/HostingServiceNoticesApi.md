# hostinger_api.HostingServiceNoticesApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_service_notices_v1**](HostingServiceNoticesApi.md#list_service_notices_v1) | **GET** /api/hosting/v1/service-notices | List service notices


# **list_service_notices_v1**
> HostingListServiceNoticesV1200Response list_service_notices_v1(page=page, per_page=per_page, order_ids=order_ids, types=types, website_domains=website_domains, is_in_effect=is_in_effect)

List service notices

Returns the restrictions and suspensions on the Web and Cloud hosting plans the authenticated
client owns or has full access to. It answers why a website is down, unreachable, suspended or
showing a visitor check (captcha), and every parameter is optional.

Each item has a `type`: `recaptcha` (visitors pass a check before the website opens),
`temporary_block` (requests are answered with HTTP 408 for a while), `ip_drop` (traffic to the
server IP is dropped), `database_restriction` (the database's users cannot connect for a while)
or `suspension` (one website or the whole plan is suspended). `scope` tells what it applies to,
`is_in_effect` whether it applies right now, and `note` carries the message from Hostinger about
it; for a suspension it explains the reason when there is a message for it.

Items in effect come first, then the newest. Ended ones are included; suspensions are listed
from November 2026. Use `website_domains` to get what affects the given websites: their own
items and the plan-wide ones (whole plan, account, server IP, database).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_list_service_notices_v1200_response import HostingListServiceNoticesV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingServiceNoticesApi(api_client)
    page = 1 # int | Page number (optional)
    per_page = 25 # int | Number of items per page (optional) (default to 25)
    order_ids = [[12345,67890]] # List[int] | Only notices of these orders (optional)
    types = ['[\"suspension\",\"ip_drop\"]'] # List[str] | Only notices of these types (optional)
    website_domains = ['[\"example.com\"]'] # List[str] | Only what affects these websites: the notices on them and every notice of their plans (whole plan, account, server IP and database ones). Exact domains, a leading www. is ignored. At most 10. (optional)
    is_in_effect = true # bool | When true, returns only the notices that apply right now. When false, only the others. When omitted, all. (optional)

    try:
        # List service notices
        api_response = api_instance.list_service_notices_v1(page=page, per_page=per_page, order_ids=order_ids, types=types, website_domains=website_domains, is_in_effect=is_in_effect)
        print("The response of HostingServiceNoticesApi->list_service_notices_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingServiceNoticesApi->list_service_notices_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional] 
 **per_page** | **int**| Number of items per page | [optional] [default to 25]
 **order_ids** | [**List[int]**](int.md)| Only notices of these orders | [optional] 
 **types** | [**List[str]**](str.md)| Only notices of these types | [optional] 
 **website_domains** | [**List[str]**](str.md)| Only what affects these websites: the notices on them and every notice of their plans (whole plan, account, server IP and database ones). Exact domains, a leading www. is ignored. At most 10. | [optional] 
 **is_in_effect** | **bool**| When true, returns only the notices that apply right now. When false, only the others. When omitted, all. | [optional] 

### Return type

[**HostingListServiceNoticesV1200Response**](HostingListServiceNoticesV1200Response.md)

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

