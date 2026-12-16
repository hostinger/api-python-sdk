# hostinger_api.ManagedAppsDataCentersApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_data_centers_v1**](ManagedAppsDataCentersApi.md#list_data_centers_v1) | **GET** /api/managed-apps/v1/data-centers | List data centers


# **list_data_centers_v1**
> List[ManagedAppsV1DataCenterDataCenterResource] list_data_centers_v1()

List data centers

Retrieve the complete list of data centers a Managed apps virtual machine can be set up in or moved to,
ordered by name.

Use this endpoint to choose a location before setting up or moving a virtual machine.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_data_center_data_center_resource import ManagedAppsV1DataCenterDataCenterResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsDataCentersApi(api_client)

    try:
        # List data centers
        api_response = api_instance.list_data_centers_v1()
        print("The response of ManagedAppsDataCentersApi->list_data_centers_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsDataCentersApi->list_data_centers_v1: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[ManagedAppsV1DataCenterDataCenterResource]**](ManagedAppsV1DataCenterDataCenterResource.md)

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

