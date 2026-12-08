# hostinger_api.ManagedAppsActionsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_action_v1**](ManagedAppsActionsApi.md#get_action_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/actions/{actionId} | Get action
[**list_actions_v1**](ManagedAppsActionsApi.md#list_actions_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/actions | List actions


# **get_action_v1**
> ManagedAppsV1ActionActionResource get_action_v1(virtual_machine_id, action_id)

Get action

Retrieve one action run on a Managed apps virtual machine, with its state.

Use this endpoint to follow an action you started until it reaches `success` or `error`.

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
    api_instance = hostinger_api.ManagedAppsActionsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    action_id = 1831 # int | Action ID

    try:
        # Get action
        api_response = api_instance.get_action_v1(virtual_machine_id, action_id)
        print("The response of ManagedAppsActionsApi->get_action_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsActionsApi->get_action_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **action_id** | **int**| Action ID | 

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
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_actions_v1**
> ManagedAppsListActionsV1200Response list_actions_v1(virtual_machine_id, page=page)

List actions

Retrieve the actions run on a Managed apps virtual machine, such as setup, start, restart, app deploys and
changes, newest first, 50 per page, each with its state.

Use this endpoint to see what happened to a virtual machine and whether its last change finished.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_list_actions_v1200_response import ManagedAppsListActionsV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsActionsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    page = 1 # int | Page number (optional)

    try:
        # List actions
        api_response = api_instance.list_actions_v1(virtual_machine_id, page=page)
        print("The response of ManagedAppsActionsApi->list_actions_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsActionsApi->list_actions_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **page** | **int**| Page number | [optional] 

### Return type

[**ManagedAppsListActionsV1200Response**](ManagedAppsListActionsV1200Response.md)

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

