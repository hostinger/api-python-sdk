# hostinger_api.ManagedAppsVirtualMachinesApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_virtual_machine_metrics_v1**](ManagedAppsVirtualMachinesApi.md#get_virtual_machine_metrics_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/metrics | Get virtual machine metrics
[**get_virtual_machine_v1**](ManagedAppsVirtualMachinesApi.md#get_virtual_machine_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId} | Get virtual machine
[**list_virtual_machines_v1**](ManagedAppsVirtualMachinesApi.md#list_virtual_machines_v1) | **GET** /api/managed-apps/v1/virtual-machines | List virtual machines
[**power_on_virtual_machine_v1**](ManagedAppsVirtualMachinesApi.md#power_on_virtual_machine_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/start | Power on virtual machine
[**recreate_virtual_machine_in_another_data_center_v1**](ManagedAppsVirtualMachinesApi.md#recreate_virtual_machine_in_another_data_center_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/move | Recreate virtual machine in another data center
[**recreate_virtual_machine_with_application_v1**](ManagedAppsVirtualMachinesApi.md#recreate_virtual_machine_with_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/recreate | Recreate virtual machine with application
[**restart_virtual_machine_without_shutdown_v1**](ManagedAppsVirtualMachinesApi.md#restart_virtual_machine_without_shutdown_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/restart | Restart virtual machine without shutdown
[**set_virtual_machine_root_password_v1**](ManagedAppsVirtualMachinesApi.md#set_virtual_machine_root_password_v1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/root-password | Set virtual machine root password
[**setup_virtual_machine_v1**](ManagedAppsVirtualMachinesApi.md#setup_virtual_machine_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/setup | Setup virtual machine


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

# **power_on_virtual_machine_v1**
> ManagedAppsV1ActionActionResource power_on_virtual_machine_v1(virtual_machine_id)

Power on virtual machine

Start a stopped Managed apps virtual machine. Its apps start with it.

Returns the start action. Follow it with its ID until it reaches `success` or `error`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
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
        # Power on virtual machine
        api_response = api_instance.power_on_virtual_machine_v1(virtual_machine_id)
        print("The response of ManagedAppsVirtualMachinesApi->power_on_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->power_on_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recreate_virtual_machine_in_another_data_center_v1**
> ManagedAppsV1ActionActionResource recreate_virtual_machine_in_another_data_center_v1(virtual_machine_id, managed_apps_v1_virtual_machine_recreate_in_data_center_request)

Recreate virtual machine in another data center

Moves the virtual machine to another data center, for when it was set up in the wrong one. It is wiped and
created again there: **its disk is erased, so the app's data and every file on it, the SSH keys, the root
password and the snapshot are lost and cannot be restored.** The app is deployed again with its settings
and compose file, without its data; **when the virtual machine is stopped or not answering, its app settings
cannot be read and the app is removed instead.** The IP addresses change; the plan, hostname and temporary
domain stay. Backups stay in the old data center: they cannot be restored after the move and are deleted
after 9 days.

A virtual machine can be moved once every 30 days (error 2064); a move that ends in `error` does not count.
Its `state` must be `running`, `stopped` or `error`. Take the data center ID from List data centers; the
data center it already runs in, shown by Get virtual machine, and a data center without free capacity are
refused.

Returns the move action. Follow it with its ID until it reaches `success` or `error`; the app deploy runs
as a second action after it, listed in the virtual machine's actions.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.models.managed_apps_v1_virtual_machine_recreate_in_data_center_request import ManagedAppsV1VirtualMachineRecreateInDataCenterRequest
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
    managed_apps_v1_virtual_machine_recreate_in_data_center_request = hostinger_api.ManagedAppsV1VirtualMachineRecreateInDataCenterRequest() # ManagedAppsV1VirtualMachineRecreateInDataCenterRequest | 

    try:
        # Recreate virtual machine in another data center
        api_response = api_instance.recreate_virtual_machine_in_another_data_center_v1(virtual_machine_id, managed_apps_v1_virtual_machine_recreate_in_data_center_request)
        print("The response of ManagedAppsVirtualMachinesApi->recreate_virtual_machine_in_another_data_center_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->recreate_virtual_machine_in_another_data_center_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **managed_apps_v1_virtual_machine_recreate_in_data_center_request** | [**ManagedAppsV1VirtualMachineRecreateInDataCenterRequest**](ManagedAppsV1VirtualMachineRecreateInDataCenterRequest.md)|  | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recreate_virtual_machine_with_application_v1**
> ManagedAppsV1ActionActionResource recreate_virtual_machine_with_application_v1(virtual_machine_id, managed_apps_v1_virtual_machine_recreate_request)

Recreate virtual machine with application

Change the app of a Managed apps virtual machine: the virtual machine is wiped, booted again for the
catalog app and the app is deployed. The IP addresses and the domain stay; every file, app and the
snapshot on the virtual machine are removed and cannot be restored. Also works for the app it already runs.

Returns the recreate action. Follow it with its ID until it reaches `success` or `error`; the app deploy
runs as a second action after it, listed in the virtual machine's actions.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.models.managed_apps_v1_virtual_machine_recreate_request import ManagedAppsV1VirtualMachineRecreateRequest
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
    managed_apps_v1_virtual_machine_recreate_request = hostinger_api.ManagedAppsV1VirtualMachineRecreateRequest() # ManagedAppsV1VirtualMachineRecreateRequest | 

    try:
        # Recreate virtual machine with application
        api_response = api_instance.recreate_virtual_machine_with_application_v1(virtual_machine_id, managed_apps_v1_virtual_machine_recreate_request)
        print("The response of ManagedAppsVirtualMachinesApi->recreate_virtual_machine_with_application_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->recreate_virtual_machine_with_application_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **managed_apps_v1_virtual_machine_recreate_request** | [**ManagedAppsV1VirtualMachineRecreateRequest**](ManagedAppsV1VirtualMachineRecreateRequest.md)|  | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restart_virtual_machine_without_shutdown_v1**
> ManagedAppsV1ActionActionResource restart_virtual_machine_without_shutdown_v1(virtual_machine_id)

Restart virtual machine without shutdown

Restart a Managed apps virtual machine. This is a hard restart: the apps on it are not shut down first,
so work they have not saved is lost. A stopped virtual machine is started.

Returns the restart action. Follow it with its ID until it reaches `success` or `error`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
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
        # Restart virtual machine without shutdown
        api_response = api_instance.restart_virtual_machine_without_shutdown_v1(virtual_machine_id)
        print("The response of ManagedAppsVirtualMachinesApi->restart_virtual_machine_without_shutdown_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->restart_virtual_machine_without_shutdown_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_virtual_machine_root_password_v1**
> ManagedAppsV1ActionActionResource set_virtual_machine_root_password_v1(virtual_machine_id, managed_apps_v1_virtual_machine_root_password_update_request)

Set virtual machine root password

Set the password of the `root` user on a Managed apps virtual machine. The virtual machine must be running.
A password that does not meet the rules, or that appears in known data leaks, is refused before anything
changes.

Returns the action that sets the password. Follow it with its ID until it reaches `success` or `error`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.models.managed_apps_v1_virtual_machine_root_password_update_request import ManagedAppsV1VirtualMachineRootPasswordUpdateRequest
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
    managed_apps_v1_virtual_machine_root_password_update_request = hostinger_api.ManagedAppsV1VirtualMachineRootPasswordUpdateRequest() # ManagedAppsV1VirtualMachineRootPasswordUpdateRequest | 

    try:
        # Set virtual machine root password
        api_response = api_instance.set_virtual_machine_root_password_v1(virtual_machine_id, managed_apps_v1_virtual_machine_root_password_update_request)
        print("The response of ManagedAppsVirtualMachinesApi->set_virtual_machine_root_password_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->set_virtual_machine_root_password_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **managed_apps_v1_virtual_machine_root_password_update_request** | [**ManagedAppsV1VirtualMachineRootPasswordUpdateRequest**](ManagedAppsV1VirtualMachineRootPasswordUpdateRequest.md)|  | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setup_virtual_machine_v1**
> ManagedAppsV1ActionActionResource setup_virtual_machine_v1(virtual_machine_id, managed_apps_v1_virtual_machine_setup_request)

Setup virtual machine

Set up a new Managed apps virtual machine, one that is waiting for setup, in a data center. With a catalog
app, the app is deployed once the virtual machine is running, settings the catalog generates are filled in,
and the time zone comes from the data center.

Leave `catalog_application_id` out to get a virtual machine running Debian 13 with Docker and no app, to use
over SSH; `environment` is refused without it. A catalog app can be deployed onto it later.

Returns the create action. Follow it with its ID until it reaches `success` or `error`; when an app is
given, the app deploy runs as a second action after it, listed in the virtual machine's actions.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.models.managed_apps_v1_virtual_machine_setup_request import ManagedAppsV1VirtualMachineSetupRequest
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
    managed_apps_v1_virtual_machine_setup_request = hostinger_api.ManagedAppsV1VirtualMachineSetupRequest() # ManagedAppsV1VirtualMachineSetupRequest | 

    try:
        # Setup virtual machine
        api_response = api_instance.setup_virtual_machine_v1(virtual_machine_id, managed_apps_v1_virtual_machine_setup_request)
        print("The response of ManagedAppsVirtualMachinesApi->setup_virtual_machine_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsVirtualMachinesApi->setup_virtual_machine_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **managed_apps_v1_virtual_machine_setup_request** | [**ManagedAppsV1VirtualMachineSetupRequest**](ManagedAppsV1VirtualMachineSetupRequest.md)|  | 

### Return type

[**ManagedAppsV1ActionActionResource**](ManagedAppsV1ActionActionResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

