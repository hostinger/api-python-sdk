# hostinger_api.ManagedAppsApplicationsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_application_settings_v1**](ManagedAppsApplicationsApi.md#get_application_settings_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Get application settings
[**list_applications_v1**](ManagedAppsApplicationsApi.md#list_applications_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications | List applications
[**restart_application_v1**](ManagedAppsApplicationsApi.md#restart_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/restart | Restart application
[**start_application_v1**](ManagedAppsApplicationsApi.md#start_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/start | Start application
[**stop_application_v1**](ManagedAppsApplicationsApi.md#stop_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/stop | Stop application


# **get_application_settings_v1**
> ManagedAppsV1ApplicationApplicationSettingsResource get_application_settings_v1(virtual_machine_id, project_name)

Get application settings

Read an installed app's docker-compose.yaml and current .env from its virtual machine.
Only non-empty .env values whose key name contains TOKEN, KEY, SECRET or PASSWORD (in any letter case)
come back as `__REDACTED__`. All other .env values and the whole docker-compose.yaml are returned as stored.
The virtual machine must be running.

Use this endpoint to review an app's configuration before changing it.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_application_application_settings_resource import ManagedAppsV1ApplicationApplicationSettingsResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsApplicationsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    project_name = 'openclaw-x7k2' # str | Docker Compose project name of the installed app

    try:
        # Get application settings
        api_response = api_instance.get_application_settings_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->get_application_settings_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->get_application_settings_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **project_name** | **str**| Docker Compose project name of the installed app | 

### Return type

[**ManagedAppsV1ApplicationApplicationSettingsResource**](ManagedAppsV1ApplicationApplicationSettingsResource.md)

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

# **list_applications_v1**
> List[ManagedAppsV1ApplicationApplicationResource] list_applications_v1(virtual_machine_id)

List applications

Retrieve the complete list of apps installed on a Managed apps virtual machine, with their Docker Compose
project name, state and catalog app.

Use this endpoint to find the `project_name` of an installed app.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_application_application_resource import ManagedAppsV1ApplicationApplicationResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsApplicationsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # List applications
        api_response = api_instance.list_applications_v1(virtual_machine_id)
        print("The response of ManagedAppsApplicationsApi->list_applications_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->list_applications_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**List[ManagedAppsV1ApplicationApplicationResource]**](ManagedAppsV1ApplicationApplicationResource.md)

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

# **restart_application_v1**
> ManagedAppsV1ActionActionResource restart_application_v1(virtual_machine_id, project_name)

Restart application

Restart an installed app's containers on its virtual machine. The containers are kept,
so changes to the .env or images are not applied; save the settings or update the app for that.
The virtual machine must be running.

The action finishes once the app is ready to use, which can take a few minutes.
Follow it with the returned action ID until it reaches `success` or `error`.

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
    api_instance = hostinger_api.ManagedAppsApplicationsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    project_name = 'openclaw-x7k2' # str | Docker Compose project name of the installed app

    try:
        # Restart application
        api_response = api_instance.restart_application_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->restart_application_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->restart_application_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **project_name** | **str**| Docker Compose project name of the installed app | 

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

# **start_application_v1**
> ManagedAppsV1ActionActionResource start_application_v1(virtual_machine_id, project_name)

Start application

Start an installed app's stopped containers on its virtual machine.
The virtual machine must be running.

The action finishes once the app is ready to use, which can take a few minutes.
Follow it with the returned action ID until it reaches `success` or `error`.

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
    api_instance = hostinger_api.ManagedAppsApplicationsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    project_name = 'openclaw-x7k2' # str | Docker Compose project name of the installed app

    try:
        # Start application
        api_response = api_instance.start_application_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->start_application_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->start_application_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **project_name** | **str**| Docker Compose project name of the installed app | 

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

# **stop_application_v1**
> ManagedAppsV1ActionActionResource stop_application_v1(virtual_machine_id, project_name)

Stop application

Stop an installed app's containers on its virtual machine. Files, the .env and data volumes are kept,
and a stopped app stays stopped when the virtual machine restarts.
The virtual machine must be running.

Follow the returned action ID until it reaches `success` or `error`.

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
    api_instance = hostinger_api.ManagedAppsApplicationsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    project_name = 'openclaw-x7k2' # str | Docker Compose project name of the installed app

    try:
        # Stop application
        api_response = api_instance.stop_application_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->stop_application_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->stop_application_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **project_name** | **str**| Docker Compose project name of the installed app | 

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

