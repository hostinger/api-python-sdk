# hostinger_api.ManagedAppsApplicationsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_application_v1**](ManagedAppsApplicationsApi.md#delete_application_v1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Delete application
[**get_application_containers_v1**](ManagedAppsApplicationsApi.md#get_application_containers_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/containers | Get application containers
[**get_application_logs_v1**](ManagedAppsApplicationsApi.md#get_application_logs_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/logs | Get application logs
[**get_application_settings_v1**](ManagedAppsApplicationsApi.md#get_application_settings_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Get application settings
[**list_applications_v1**](ManagedAppsApplicationsApi.md#list_applications_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications | List applications
[**restart_application_v1**](ManagedAppsApplicationsApi.md#restart_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/restart | Restart application
[**save_application_settings_v1**](ManagedAppsApplicationsApi.md#save_application_settings_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/deploy | Save application settings
[**start_application_v1**](ManagedAppsApplicationsApi.md#start_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/start | Start application
[**stop_application_v1**](ManagedAppsApplicationsApi.md#stop_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/stop | Stop application
[**update_application_v1**](ManagedAppsApplicationsApi.md#update_application_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/update | Update application


# **delete_application_v1**
> ManagedAppsV1ActionActionResource delete_application_v1(virtual_machine_id, project_name)

Delete application

Remove an installed app from its virtual machine with its containers, data volumes and project files,
the .env included. The data cannot be restored.
The virtual machine must be running.

Follow the returned action ID until it reaches `success` or `error`;
the app is then gone from the installed apps.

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
        # Delete application
        api_response = api_instance.delete_application_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->delete_application_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->delete_application_v1: %s\n" % e)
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

# **get_application_containers_v1**
> List[ManagedAppsV1ApplicationContainerResource] get_application_containers_v1(virtual_machine_id, project_name)

Get application containers

Read the state of every container of an installed app, such as `redis` restarting or the app `unhealthy`.
The main service decides whether the app is ready; other services never fail an app action.
The virtual machine must be running.

Use this endpoint to find which service keeps an app from working.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_application_container_resource import ManagedAppsV1ApplicationContainerResource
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
        # Get application containers
        api_response = api_instance.get_application_containers_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->get_application_containers_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->get_application_containers_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **project_name** | **str**| Docker Compose project name of the installed app | 

### Return type

[**List[ManagedAppsV1ApplicationContainerResource]**](ManagedAppsV1ApplicationContainerResource.md)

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

# **get_application_logs_v1**
> List[ManagedAppsV1ApplicationLogResource] get_application_logs_v1(virtual_machine_id, project_name)

Get application logs

Read the last 300 log lines of every container of an installed app, grouped by container and oldest first.
When the logs are too large, a container keeps only its most recent lines behind a truncation notice;
when Docker could not read them, an `[error]` item says why.
The virtual machine must be running.

Use this endpoint to find out why an app does not start or misbehaves.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_application_log_resource import ManagedAppsV1ApplicationLogResource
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
        # Get application logs
        api_response = api_instance.get_application_logs_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->get_application_logs_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->get_application_logs_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **project_name** | **str**| Docker Compose project name of the installed app | 

### Return type

[**List[ManagedAppsV1ApplicationLogResource]**](ManagedAppsV1ApplicationLogResource.md)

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

# **save_application_settings_v1**
> ManagedAppsV1ActionActionResource save_application_settings_v1(virtual_machine_id, project_name, managed_apps_v1_application_save_settings_request)

Save application settings

Save an installed app's docker-compose.yaml, .env or both, and redeploy the app with them.
Read both with Get application settings first and send each file whole, `__REDACTED__` values unchanged.
The virtual machine must be running.

All containers are recreated, so the app is down for a few seconds; data volumes keep their data.
Follow the returned action ID until it reaches `success` or `error`: on `error` the files are
saved but the deploy failed, and the app's logs say why.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_action_action_resource import ManagedAppsV1ActionActionResource
from hostinger_api.models.managed_apps_v1_application_save_settings_request import ManagedAppsV1ApplicationSaveSettingsRequest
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
    managed_apps_v1_application_save_settings_request = hostinger_api.ManagedAppsV1ApplicationSaveSettingsRequest() # ManagedAppsV1ApplicationSaveSettingsRequest | 

    try:
        # Save application settings
        api_response = api_instance.save_application_settings_v1(virtual_machine_id, project_name, managed_apps_v1_application_save_settings_request)
        print("The response of ManagedAppsApplicationsApi->save_application_settings_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->save_application_settings_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **project_name** | **str**| Docker Compose project name of the installed app | 
 **managed_apps_v1_application_save_settings_request** | [**ManagedAppsV1ApplicationSaveSettingsRequest**](ManagedAppsV1ApplicationSaveSettingsRequest.md)|  | 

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

# **update_application_v1**
> ManagedAppsV1ActionActionResource update_application_v1(virtual_machine_id, project_name)

Update application

Pull the latest images of an installed app and recreate its containers. Settings are not changed,
and services pinned to an image tag keep that tag.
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
        # Update application
        api_response = api_instance.update_application_v1(virtual_machine_id, project_name)
        print("The response of ManagedAppsApplicationsApi->update_application_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsApplicationsApi->update_application_v1: %s\n" % e)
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

