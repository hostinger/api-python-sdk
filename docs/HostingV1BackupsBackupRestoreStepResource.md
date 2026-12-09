# HostingV1BackupsBackupRestoreStepResource

Step of a website or WordPress backup restore.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the restore step | 
**snapshot_name** | **str** | Name of the restored backup part | 
**domain** | **str** | Domain of the restored website, &#x60;null&#x60; when the step has none | 
**paths** | **List[str]** | Restored files and directories, each the account username followed by the path inside the home directory; &#x60;null&#x60; when the step restored no files or the paths were not recorded | 
**database_name** | **str** | Restored database, &#x60;null&#x60; when the step has no database | 
**type** | **str** | What the step restores | 
**status** | **str** | &#x60;processing&#x60; while the step runs, then &#x60;completed&#x60; or &#x60;failed&#x60; | 
**error** | **str** | Why the step failed, &#x60;null&#x60; when it did not fail or no reason was recorded | 
**error_code** | **str** | Machine-readable reason of &#x60;error&#x60;, &#x60;null&#x60; when &#x60;error&#x60; is &#x60;null&#x60; | 
**created_at** | **datetime** | When the step was started | 
**completed_at** | **datetime** | When the step finished, &#x60;null&#x60; while it is processing | 

## Example

```python
from hostinger_api.models.hosting_v1_backups_backup_restore_step_resource import HostingV1BackupsBackupRestoreStepResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1BackupsBackupRestoreStepResource from a JSON string
hosting_v1_backups_backup_restore_step_resource_instance = HostingV1BackupsBackupRestoreStepResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1BackupsBackupRestoreStepResource.to_json())

# convert the object into a dict
hosting_v1_backups_backup_restore_step_resource_dict = hosting_v1_backups_backup_restore_step_resource_instance.to_dict()
# create an instance of HostingV1BackupsBackupRestoreStepResource from a dict
hosting_v1_backups_backup_restore_step_resource_from_dict = HostingV1BackupsBackupRestoreStepResource.from_dict(hosting_v1_backups_backup_restore_step_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


