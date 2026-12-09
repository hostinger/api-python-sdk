# HostingV1BackupsBackupRequestResource

Backup operation running in the background.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Backup request ID (UUID), as returned when the backup was requested | 
**type** | **str** | &#x60;create&#x60; for a backup of the account, such as one requested through this API; &#x60;download_prepare&#x60; for a backup being prepared for download in hPanel. | 
**status** | **str** | &#x60;pending&#x60; while the operation runs, then &#x60;completed&#x60; or &#x60;failed&#x60; | 
**created_at** | **datetime** | When the backup operation was requested | 
**updated_at** | **datetime** | When the status last changed | 
**error** | **str** | Why the operation failed, &#x60;null&#x60; unless the status is &#x60;failed&#x60; | 
**archive_id** | **str** | ID of the created backup, &#x60;null&#x60; until a &#x60;create&#x60; request is &#x60;completed&#x60; | 
**snapshot_id** | **str** | ID of the backup part being prepared for download, &#x60;null&#x60; unless the type is &#x60;download_prepare&#x60; | 

## Example

```python
from hostinger_api.models.hosting_v1_backups_backup_request_resource import HostingV1BackupsBackupRequestResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1BackupsBackupRequestResource from a JSON string
hosting_v1_backups_backup_request_resource_instance = HostingV1BackupsBackupRequestResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1BackupsBackupRequestResource.to_json())

# convert the object into a dict
hosting_v1_backups_backup_request_resource_dict = hosting_v1_backups_backup_request_resource_instance.to_dict()
# create an instance of HostingV1BackupsBackupRequestResource from a dict
hosting_v1_backups_backup_request_resource_from_dict = HostingV1BackupsBackupRequestResource.from_dict(hosting_v1_backups_backup_request_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


