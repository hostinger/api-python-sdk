# hostinger_api.ManagedAppsSnapshotsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_virtual_machine_snapshot_v1**](ManagedAppsSnapshotsApi.md#delete_virtual_machine_snapshot_v1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Delete virtual machine snapshot
[**get_virtual_machine_snapshot_v1**](ManagedAppsSnapshotsApi.md#get_virtual_machine_snapshot_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Get virtual machine snapshot
[**restore_virtual_machine_snapshot_v1**](ManagedAppsSnapshotsApi.md#restore_virtual_machine_snapshot_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot/restore | Restore virtual machine snapshot
[**take_virtual_machine_snapshot_v1**](ManagedAppsSnapshotsApi.md#take_virtual_machine_snapshot_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Take virtual machine snapshot


# **delete_virtual_machine_snapshot_v1**
> ManagedAppsV1ActionActionResource delete_virtual_machine_snapshot_v1(virtual_machine_id)

Delete virtual machine snapshot

Delete the snapshot of a Managed apps virtual machine. A deleted snapshot cannot be restored.

Returns the delete action. Follow it with its ID until it reaches `success` or `error`.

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
    api_instance = hostinger_api.ManagedAppsSnapshotsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # Delete virtual machine snapshot
        api_response = api_instance.delete_virtual_machine_snapshot_v1(virtual_machine_id)
        print("The response of ManagedAppsSnapshotsApi->delete_virtual_machine_snapshot_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsSnapshotsApi->delete_virtual_machine_snapshot_v1: %s\n" % e)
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

# **get_virtual_machine_snapshot_v1**
> ManagedAppsV1SnapshotSnapshotResource get_virtual_machine_snapshot_v1(virtual_machine_id)

Get virtual machine snapshot

Retrieve the snapshot of a Managed apps virtual machine. A virtual machine keeps one snapshot at most, for one
day after it is taken.

Returns 404 when the virtual machine has no snapshot.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_snapshot_snapshot_resource import ManagedAppsV1SnapshotSnapshotResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsSnapshotsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # Get virtual machine snapshot
        api_response = api_instance.get_virtual_machine_snapshot_v1(virtual_machine_id)
        print("The response of ManagedAppsSnapshotsApi->get_virtual_machine_snapshot_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsSnapshotsApi->get_virtual_machine_snapshot_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 

### Return type

[**ManagedAppsV1SnapshotSnapshotResource**](ManagedAppsV1SnapshotSnapshotResource.md)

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

# **restore_virtual_machine_snapshot_v1**
> ManagedAppsV1ActionActionResource restore_virtual_machine_snapshot_v1(virtual_machine_id)

Restore virtual machine snapshot

Restore the disk of a Managed apps virtual machine to its snapshot. **Every change made on the virtual
machine since the snapshot was taken is lost** and cannot be recovered. The virtual machine restarts; the
snapshot is kept.

Returns the restore action. Follow it with its ID until it reaches `success` or `error`.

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
    api_instance = hostinger_api.ManagedAppsSnapshotsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # Restore virtual machine snapshot
        api_response = api_instance.restore_virtual_machine_snapshot_v1(virtual_machine_id)
        print("The response of ManagedAppsSnapshotsApi->restore_virtual_machine_snapshot_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsSnapshotsApi->restore_virtual_machine_snapshot_v1: %s\n" % e)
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

# **take_virtual_machine_snapshot_v1**
> ManagedAppsV1ActionActionResource take_virtual_machine_snapshot_v1(virtual_machine_id)

Take virtual machine snapshot

Take a snapshot of the disk of a Managed apps virtual machine, to restore it to this point later. The
snapshot is kept for one day.

**Taking a snapshot replaces the existing one**, which cannot be restored afterwards.

Returns the snapshot action. Follow it with its ID until it reaches `success` or `error`.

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
    api_instance = hostinger_api.ManagedAppsSnapshotsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID

    try:
        # Take virtual machine snapshot
        api_response = api_instance.take_virtual_machine_snapshot_v1(virtual_machine_id)
        print("The response of ManagedAppsSnapshotsApi->take_virtual_machine_snapshot_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsSnapshotsApi->take_virtual_machine_snapshot_v1: %s\n" % e)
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

