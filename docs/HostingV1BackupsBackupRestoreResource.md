# HostingV1BackupsBackupRestoreResource

Backup restore of a hosting account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the restore | 
**snapshot_name** | **str** | Name of the restored backup part, &#x60;null&#x60; for website and WordPress restores | 
**domain** | **str** | Domain of the restored website, followed by its subdirectory when it has one; &#x60;null&#x60; for other restores | 
**paths** | **List[str]** | Restored files and directories, each the account username followed by the path inside the home directory; the username alone means the whole home directory. Website and WordPress restores list the paths of their files step. &#x60;null&#x60; when the whole files backup was restored, the restore has no files, or the paths were not recorded | 
**database_name** | **str** | Restored database; website and WordPress restores show the database of their database step. &#x60;null&#x60; when the restore has no database | 
**type** | **str** | What was restored | 
**status** | **str** | &#x60;processing&#x60; while the restore runs, then &#x60;completed&#x60; or &#x60;failed&#x60; | 
**error** | **str** | Why the restore failed, &#x60;null&#x60; when it did not fail or no reason was recorded | 
**error_code** | **str** | Machine-readable reason of &#x60;error&#x60;, such as &#x60;disk_quota_exceeded&#x60;, &#x60;null&#x60; when &#x60;error&#x60; is &#x60;null&#x60;. A restore with steps reports the failure of the step that failed; &#x60;unknown&#x60; when the failure is not recognised. New codes can be added, so handle unlisted values | 
**created_at** | **datetime** | When the restore was started | 
**completed_at** | **datetime** | When the restore finished, &#x60;null&#x60; while it is processing | 
**children** | [**List[HostingV1BackupsBackupRestoreStepResource]**](HostingV1BackupsBackupRestoreStepResource.md) | Array of [&#x60;Hosting.V1.Backups.BackupRestoreStepResource&#x60;](#model/hostingv1backupsbackuprestorestepresource) | 

## Example

```python
from hostinger_api.models.hosting_v1_backups_backup_restore_resource import HostingV1BackupsBackupRestoreResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1BackupsBackupRestoreResource from a JSON string
hosting_v1_backups_backup_restore_resource_instance = HostingV1BackupsBackupRestoreResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1BackupsBackupRestoreResource.to_json())

# convert the object into a dict
hosting_v1_backups_backup_restore_resource_dict = hosting_v1_backups_backup_restore_resource_instance.to_dict()
# create an instance of HostingV1BackupsBackupRestoreResource from a dict
hosting_v1_backups_backup_restore_resource_from_dict = HostingV1BackupsBackupRestoreResource.from_dict(hosting_v1_backups_backup_restore_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


