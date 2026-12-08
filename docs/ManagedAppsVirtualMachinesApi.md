# hostinger_api.ManagedAppsVirtualMachinesApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_virtual_machine_metrics_v1**](ManagedAppsVirtualMachinesApi.md#get_virtual_machine_metrics_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/metrics | Get virtual machine metrics
[**get_virtual_machine_v1**](ManagedAppsVirtualMachinesApi.md#get_virtual_machine_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId} | Get virtual machine
[**list_virtual_machines_v1**](ManagedAppsVirtualMachinesApi.md#list_virtual_machines_v1) | **GET** /api/managed-apps/v1/virtual-machines | List virtual machines


# **get_virtual_machine_metrics_v1**
> ManagedAppsV1MetricsMetricsResource get_virtual_machine_metrics_v1(virtual_machine_id, period)

Get virtual machine metrics

Retrieve CPU, memory, disk and network usage of a Managed apps virtual machine over a trailing period.
A value is `null` when no data was collected for that interval.

Use this endpoint to check whether an app is short of CPU, memory or disk.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_metrics_metrics_resource import ManagedAppsV1MetricsMetricsResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsVirtualMachinesApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    period = 'daily' # str | Trailing time range: `daily` (last 24 hours, 10-minute points), `weekly` (last 7 days, 1-hour points), `monthly` (last 30 days, 1-hour points) or `6months` (last 180 days, 1-day points)

    try:
        # Get virtual machine metrics
        api_response = api_instance.get_virtual_machine_metrics_v1(virtual_machine_id, period)
        print("The response of ManagedAppsVirtualMachinesApi->get_virtual_machine_metrics_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->get_virtual_machine_metrics_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **period** | **str**| Trailing time range: &#x60;daily&#x60; (last 24 hours, 10-minute points), &#x60;weekly&#x60; (last 7 days, 1-hour points), &#x60;monthly&#x60; (last 30 days, 1-hour points) or &#x60;6months&#x60; (last 180 days, 1-day points) | 

### Return type

[**ManagedAppsV1MetricsMetricsResource**](ManagedAppsV1MetricsMetricsResource.md)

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

# **get_virtual_machine_v1**
> ManagedAppsV1VirtualMachineVirtualMachineResource get_virtual_machine_v1(virtual_machine_id)

Get virtual machine

Retrieve a Managed apps virtual machine with its domains, IP addresses and installed apps.

Use this endpoint to follow the virtual machine `state` and `action_lock`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_virtual_machine_virtual_machine_resource import ManagedAppsV1VirtualMachineVirtualMachineResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsVirtualMachinesApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # Get virtual machine
        api_response = api_instance.get_virtual_machine_v1(virtual_machine_id)
        print("The response of ManagedAppsVirtualMachinesApi->get_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->get_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**ManagedAppsV1VirtualMachineVirtualMachineResource**](ManagedAppsV1VirtualMachineVirtualMachineResource.md)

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

# **list_virtual_machines_v1**
> List[ManagedAppsV1VirtualMachineVirtualMachineResource] list_virtual_machines_v1()

List virtual machines

Retrieve the complete list of your Managed apps virtual machines, newest first, with their domains,
IP addresses and installed apps. Virtual machines waiting for setup are included in the `initial` state,
and destroyed ones stay listed in the `destroyed` state.

Use this endpoint to find a virtual machine and the app running on it.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_virtual_machine_virtual_machine_resource import ManagedAppsV1VirtualMachineVirtualMachineResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsVirtualMachinesApi(api_client)

    try:
        # List virtual machines
        api_response = api_instance.list_virtual_machines_v1()
        print("The response of ManagedAppsVirtualMachinesApi->list_virtual_machines_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->list_virtual_machines_v1: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[ManagedAppsV1VirtualMachineVirtualMachineResource]**](ManagedAppsV1VirtualMachineVirtualMachineResource.md)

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

