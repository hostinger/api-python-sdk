# hostinger_api.ManagedAppsBackupsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_virtual_machine_backups_v1**](ManagedAppsBackupsApi.md#list_virtual_machine_backups_v1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/backups | List virtual machine backups
[**restore_virtual_machine_backup_v1**](ManagedAppsBackupsApi.md#restore_virtual_machine_backup_v1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/backups/{backupId}/restore | Restore virtual machine backup


# **list_virtual_machine_backups_v1**
> List[ManagedAppsV1BackupBackupResource] list_virtual_machine_backups_v1(virtual_machine_id, type=type)

List virtual machine backups

Retrieve the backups of a Managed apps virtual machine, newest first: queued, running and completed ones,
and failed or cancelled ones for two days.

Use the ID of a `completed` backup to restore it.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.managed_apps_v1_backup_backup_resource import ManagedAppsV1BackupBackupResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.ManagedAppsBackupsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    type = 'weekly' # str | Only backups of this type (optional)

    try:
        # List virtual machine backups
        api_response = api_instance.list_virtual_machine_backups_v1(virtual_machine_id, type=type)
        print("The response of ManagedAppsBackupsApi->list_virtual_machine_backups_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsBackupsApi->list_virtual_machine_backups_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **type** | **str**| Only backups of this type | [optional] 

### Return type

[**List[ManagedAppsV1BackupBackupResource]**](ManagedAppsV1BackupBackupResource.md)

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

# **restore_virtual_machine_backup_v1**
> ManagedAppsV1ActionActionResource restore_virtual_machine_backup_v1(virtual_machine_id, backup_id)

Restore virtual machine backup

Restore the disk of a Managed apps virtual machine to a backup. The disk goes back to the day the backup was
taken: **every change made on the virtual machine since then is lost** and cannot be recovered. The snapshot
of the virtual machine is deleted too, and the virtual machine restarts.

Only `completed` backups can be restored; any other answers 404. The virtual machine must be running,
stopped or in error, with no unfinished actions.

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
    api_instance = hostinger_api.ManagedAppsBackupsApi(api_client)
    virtual_machine_id = '0f9c1d2e-7b4a-4c3d-9e8f-1a2b3c4d5e6f' # str | Virtual machine ID
    backup_id = 7 # int | Backup ID

    try:
        # Restore virtual machine backup
        api_response = api_instance.restore_virtual_machine_backup_v1(virtual_machine_id, backup_id)
        print("The response of ManagedAppsBackupsApi->restore_virtual_machine_backup_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ManagedAppsBackupsApi->restore_virtual_machine_backup_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **virtual_machine_id** | **str**| Virtual machine ID | 
 **backup_id** | **int**| Backup ID | 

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

