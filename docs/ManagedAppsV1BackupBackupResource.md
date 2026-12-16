# ManagedAppsV1BackupBackupResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Backup ID | [optional] 
**type** | **str** |  | [optional] 
**state** | **str** | Only &#x60;completed&#x60; backups can be restored | [optional] 
**size** | **int** | Size of the backed up disk in bytes, once completed | [optional] 
**created_at** | **datetime** | When the backup was queued | [optional] 
**completed_at** | **datetime** |  | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_backup_backup_resource import ManagedAppsV1BackupBackupResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1BackupBackupResource from a JSON string
managed_apps_v1_backup_backup_resource_instance = ManagedAppsV1BackupBackupResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1BackupBackupResource.to_json())

# convert the object into a dict
managed_apps_v1_backup_backup_resource_dict = managed_apps_v1_backup_backup_resource_instance.to_dict()
# create an instance of ManagedAppsV1BackupBackupResource from a dict
managed_apps_v1_backup_backup_resource_from_dict = ManagedAppsV1BackupBackupResource.from_dict(managed_apps_v1_backup_backup_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


