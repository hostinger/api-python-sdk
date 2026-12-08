# hostinger_api.ManagedAppsCatalogApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_catalog_app_v1**](ManagedAppsCatalogApi.md#get_catalog_app_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/catalog/{catalogApplicationId} | Get catalog app
[**list_catalog_apps_v1**](ManagedAppsCatalogApi.md#list_catalog_apps_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/catalog | List catalog apps


# **get_catalog_app_v1**
> ManagedAppsV1CatalogCatalogApplicationDetailsResource get_catalog_app_v1(virtual_machine_id, catalog_application_id)

Get catalog app

Retrieve a catalog app with the variables its .env takes. Each variable's `default` is the value generated
for this virtual machine, such as a fresh access key, or the catalog default.

Use this endpoint to see which variables an app needs before deploying it.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_catalog_catalog_application_details_resource import ManagedAppsV1CatalogCatalogApplicationDetailsResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsCatalogApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    catalog_application_id = 6 # int | Catalog app ID

    try:
        # Get catalog app
        api_response = api_instance.get_catalog_app_v1(virtual_machine_id, catalog_application_id)
        print("The response of ManagedAppsCatalogApi->get_catalog_app_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsCatalogApi->get_catalog_app_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **catalog_application_id** | **int**| Catalog app ID | 

### Return type

[**ManagedAppsV1CatalogCatalogApplicationDetailsResource**](ManagedAppsV1CatalogCatalogApplicationDetailsResource.md)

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

# **list_catalog_apps_v1**
> List[ManagedAppsV1CatalogCatalogApplicationResource] list_catalog_apps_v1(virtual_machine_id)

List catalog apps

Retrieve the complete list of Managed apps catalog apps, ordered by name; the list is the same for every
virtual machine.

Use this endpoint to choose an app and find its catalog app ID.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_catalog_catalog_application_resource import ManagedAppsV1CatalogCatalogApplicationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsCatalogApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # List catalog apps
        api_response = api_instance.list_catalog_apps_v1(virtual_machine_id)
        print("The response of ManagedAppsCatalogApi->list_catalog_apps_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsCatalogApi->list_catalog_apps_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**List[ManagedAppsV1CatalogCatalogApplicationResource]**](ManagedAppsV1CatalogCatalogApplicationResource.md)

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

