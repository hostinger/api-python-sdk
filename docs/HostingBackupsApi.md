# hostinger_api.HostingBackupsApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_account_backup_v1**](HostingBackupsApi.md#create_account_backup_v1) | **POST** /api/hosting/v1/accounts/{username}/backups | Create account backup
[**list_account_backup_requests_v1**](HostingBackupsApi.md#list_account_backup_requests_v1) | **GET** /api/hosting/v1/accounts/{username}/backups/requests | List account backup requests
[**list_account_backup_restores_v1**](HostingBackupsApi.md#list_account_backup_restores_v1) | **GET** /api/hosting/v1/accounts/{username}/backups/restores | List account backup restores
[**list_backup_snapshots_v1**](HostingBackupsApi.md#list_backup_snapshots_v1) | **GET** /api/hosting/v1/accounts/{username}/backups/snapshots | List backup snapshots
[**restore_database_from_backup_v1**](HostingBackupsApi.md#restore_database_from_backup_v1) | **POST** /api/hosting/v1/accounts/{username}/backups/restores/databases | Restore database from backup
[**restore_files_from_backup_v1**](HostingBackupsApi.md#restore_files_from_backup_v1) | **POST** /api/hosting/v1/accounts/{username}/backups/restores/files | Restore files from backup


# **create_account_backup_v1**
> HostingV1BackupsBackupRequestResource create_account_backup_v1(username)

Create account backup

Requests a new backup of the whole hosting account: its files and databases. Use it to
take a fresh backup before changing a website, such as updating WordPress or its plugins.

The backup is created in the background: the response returns right away with the backup
request in `status: pending`. Poll
GET /api/hosting/v1/accounts/{username}/backups/requests every minute or so and find the
request by its `id`: it becomes `completed` with the `archive_id` of the new backup, or
`failed` with the reason in `error`. Requests are listed for a few hours only.

Only one backup of an account can be created at a time: while one is pending the endpoint
returns 409 with its `backup_request_id`; follow that request instead of retrying.

A backup cannot be requested within 24 hours of the previous manual backup, or within
1 hour of an automatic one: the endpoint then returns 429 with a `Retry-After` header
giving the seconds to wait. Do not retry before then.

Returns 422 when the hosting plan does not include manual backups: they come with Business
and higher plans, not with Starter, Premium or free trial plans.
Provide the hosting account username in the path; it can be obtained from
GET /api/hosting/v1/websites (the `username` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_backups_backup_request_resource import HostingV1BackupsBackupRequestResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingBackupsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

    try:
        # Create account backup
        api_response = api_instance.create_account_backup_v1(username)
        print("The response of HostingBackupsApi->create_account_backup_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingBackupsApi->create_account_backup_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 

### Return type

[**HostingV1BackupsBackupRequestResource**](HostingV1BackupsBackupRequestResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**409** | Conflict response: a backup of the account is already being created. Poll GET /api/hosting/v1/accounts/{username}/backups/requests for the returned &#x60;backup_request_id&#x60; until it is &#x60;completed&#x60; or &#x60;failed&#x60;. When &#x60;backup_request_id&#x60; is null, wait and list the requests. |  -  |
**429** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_account_backup_requests_v1**
> List[HostingV1BackupsBackupRequestResource] list_account_backup_requests_v1(username)

List account backup requests

Returns the recent backup requests of the hosting account, newest first. Use it to follow a
backup requested with POST /api/hosting/v1/accounts/{username}/backups: find the request by
its `id`. It stays `pending` while the backup is created, then becomes `completed` with the
`archive_id` of the new backup, or `failed` with the reason in `error`.

Backups requested through this API have the type `create`. The list can also contain
`download_prepare` requests, which follow a backup being prepared for download in hPanel.

Requests are listed for a few hours only; a request that no longer appears is not running.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_backups_backup_request_resource import HostingV1BackupsBackupRequestResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingBackupsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.

    try:
        # List account backup requests
        api_response = api_instance.list_account_backup_requests_v1(username)
        print("The response of HostingBackupsApi->list_account_backup_requests_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingBackupsApi->list_account_backup_requests_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 

### Return type

[**List[HostingV1BackupsBackupRequestResource]**](HostingV1BackupsBackupRequestResource.md)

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

# **list_account_backup_restores_v1**
> List[HostingV1BackupsBackupRestoreResource] list_account_backup_restores_v1(username, types=types)

List account backup restores

Returns the 10 most recent backup restores of the hosting account, newest first, in any
status. Use it to check whether a restore is still `processing`, has `completed`, or has
`failed`; a failed restore gives the reason in `error` and `error_code` when one was
recorded. A restore of the account is running when any listed restore is `processing`.

Each restore says what it restored: `domain` for a website, `paths` for files and
`database_name` for a database. Website and WordPress restores list their files and
database steps under `children`, each with its own status.

Use `types` to list only restores of some types, e.g. `types=files,databases`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_backups_backup_restore_resource import HostingV1BackupsBackupRestoreResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingBackupsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    types = ['[\"files\",\"databases\"]'] # List[str] | Filter by restore type, e.g. files,databases. Accepts a comma-separated list. When omitted, restores of every type are listed. (optional)

    try:
        # List account backup restores
        api_response = api_instance.list_account_backup_restores_v1(username, types=types)
        print("The response of HostingBackupsApi->list_account_backup_restores_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingBackupsApi->list_account_backup_restores_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **types** | [**List[str]**](str.md)| Filter by restore type, e.g. files,databases. Accepts a comma-separated list. When omitted, restores of every type are listed. | [optional] 

### Return type

[**List[HostingV1BackupsBackupRestoreResource]**](HostingV1BackupsBackupRestoreResource.md)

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

# **list_backup_snapshots_v1**
> List[HostingV1BackupsBackupSnapshotResource] list_backup_snapshots_v1(username, types=types)

List backup snapshots

Returns the snapshots of the hosting account's backups from the last 49 days, newest first.
A backup is taken of the whole account at a point in time; each snapshot of it holds the
files of the account or one database. Use it to tell which backups exist, of which type and
from when.

Use `types` to list only snapshots of some types, e.g. `types=files,databases`. The list
holds no download links.

To restore from a snapshot, pass its `archive_id` and `snapshot_id` to `Restore files from
backup` or `Restore database from backup`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_backups_backup_snapshot_resource import HostingV1BackupsBackupSnapshotResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingBackupsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    types = ['[\"files\",\"databases\"]'] # List[str] | Filter by snapshot type, e.g. files,databases. Accepts a comma-separated list. When omitted, snapshots of every type are listed. (optional)

    try:
        # List backup snapshots
        api_response = api_instance.list_backup_snapshots_v1(username, types=types)
        print("The response of HostingBackupsApi->list_backup_snapshots_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingBackupsApi->list_backup_snapshots_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **types** | [**List[str]**](str.md)| Filter by snapshot type, e.g. files,databases. Accepts a comma-separated list. When omitted, snapshots of every type are listed. | [optional] 

### Return type

[**List[HostingV1BackupsBackupSnapshotResource]**](HostingV1BackupsBackupSnapshotResource.md)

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

# **restore_database_from_backup_v1**
> HostingV1BackupsStartedBackupRestoreResource restore_database_from_backup_v1(username, hosting_v1_backups_restore_database_request)

Restore database from backup

Restores one database of the hosting account from a `databases` backup snapshot,
replacing its current content. Everything written to the database since the snapshot
(new posts, orders, users, settings) is lost. Confirm with the user before calling it:
tell them which database will be restored and from which snapshot date.

It restores no files, so website files (themes, plugins, uploads, wp-config.php) stay as
they are now. For a full website restore, also call `Restore files from backup`.

Take `archive_id` and `snapshot_id` of a `databases` snapshot from `List backup snapshots`
(`types=databases`); `database_name` is that snapshot's `name` up to its first dot, e.g.
`u123456789_wordpress`. A database that no longer exists is recreated only while the
account is below its plan's database limit.

The restore runs in the background: the response returns right away with the restore
`id`. Poll `List account backup restores` every minute or so and find the restore by that
`id` until its status is `completed` or `failed` (with the reason in `error`). Do not
start the restore again while it is `processing`.

Only one restore of an account can run at a time: while any restore is `processing` the
endpoint returns 409. Returns 404 when the snapshot is not a `databases` snapshot of the
account, and 422 when `database_name` does not match the snapshot, when the database
limit is reached, for demo accounts and for accounts being transferred or removed. Files
and database restores share one limit of 10 calls per minute (429 above that).
Provide the hosting account username in the path; it can be obtained from
GET /api/hosting/v1/websites (the `username` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_backups_restore_database_request import HostingV1BackupsRestoreDatabaseRequest
from hostinger_api.models.hosting_v1_backups_started_backup_restore_resource import HostingV1BackupsStartedBackupRestoreResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingBackupsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    hosting_v1_backups_restore_database_request = hostinger_api.HostingV1BackupsRestoreDatabaseRequest() # HostingV1BackupsRestoreDatabaseRequest | 

    try:
        # Restore database from backup
        api_response = api_instance.restore_database_from_backup_v1(username, hosting_v1_backups_restore_database_request)
        print("The response of HostingBackupsApi->restore_database_from_backup_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingBackupsApi->restore_database_from_backup_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **hosting_v1_backups_restore_database_request** | [**HostingV1BackupsRestoreDatabaseRequest**](HostingV1BackupsRestoreDatabaseRequest.md)|  | 

### Return type

[**HostingV1BackupsStartedBackupRestoreResource**](HostingV1BackupsStartedBackupRestoreResource.md)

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
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**429** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restore_files_from_backup_v1**
> HostingV1BackupsStartedBackupRestoreResource restore_files_from_backup_v1(username, hosting_v1_backups_restore_files_request)

Restore files from backup

Restores selected files and directories of the hosting account from a `files` backup
snapshot, overwriting their current content. Changes made to those files since the
snapshot are lost. Confirm with the user before calling it: tell them which paths will be
restored and from which snapshot date.

It restores no database, so database content (WordPress posts, orders, users, settings)
stays as it is now. For a full website restore, also call `Restore database from backup`.

Take `archive_id` and `snapshot_id` of a `files` snapshot from `List backup snapshots`
(`types=files`). Each path starts with the account username, e.g.
`u123456789/domains/example.com/public_html/`; directories end with `/`. The API cannot
list a snapshot's contents, so pass only paths that existed when the snapshot was taken: a
missing path fails the whole restore, and that shows only later as `failed` in
`List account backup restores`.

The restore runs in the background: the response returns right away with the restore
`id`. Poll `List account backup restores` every minute or so and find the restore by that
`id` until its status is `completed` or `failed` (with the reason in `error`). Do not
start the restore again while it is `processing`.

Only one restore of an account can run at a time: while any restore is `processing` the
endpoint returns 409. Returns 404 when the snapshot is not a `files` snapshot of the
account, and 422 for demo accounts and accounts being transferred or removed. Files and
database restores share one limit of 10 calls per minute (429 above that).
Provide the hosting account username in the path; it can be obtained from
GET /api/hosting/v1/websites (the `username` field).

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.hosting_v1_backups_restore_files_request import HostingV1BackupsRestoreFilesRequest
from hostinger_api.models.hosting_v1_backups_started_backup_restore_resource import HostingV1BackupsStartedBackupRestoreResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.HostingBackupsApi(api_client)
    username = 'u123456789' # str | Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations.
    hosting_v1_backups_restore_files_request = hostinger_api.HostingV1BackupsRestoreFilesRequest() # HostingV1BackupsRestoreFilesRequest | 

    try:
        # Restore files from backup
        api_response = api_instance.restore_files_from_backup_v1(username, hosting_v1_backups_restore_files_request)
        print("The response of HostingBackupsApi->restore_files_from_backup_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingBackupsApi->restore_files_from_backup_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **username** | **str**| Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | 
 **hosting_v1_backups_restore_files_request** | [**HostingV1BackupsRestoreFilesRequest**](HostingV1BackupsRestoreFilesRequest.md)|  | 

### Return type

[**HostingV1BackupsStartedBackupRestoreResource**](HostingV1BackupsStartedBackupRestoreResource.md)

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
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**429** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

