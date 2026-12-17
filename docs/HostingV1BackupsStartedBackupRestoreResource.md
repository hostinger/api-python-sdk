# HostingV1BackupsStartedBackupRestoreResource

Backup restore started in the background.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the started restore; find it by this &#x60;id&#x60; in &#x60;List account backup restores&#x60; | 

## Example

```python
from hostinger_api.models.hosting_v1_backups_started_backup_restore_resource import HostingV1BackupsStartedBackupRestoreResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1BackupsStartedBackupRestoreResource from a JSON string
hosting_v1_backups_started_backup_restore_resource_instance = HostingV1BackupsStartedBackupRestoreResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1BackupsStartedBackupRestoreResource.to_json())

# convert the object into a dict
hosting_v1_backups_started_backup_restore_resource_dict = hosting_v1_backups_started_backup_restore_resource_instance.to_dict()
# create an instance of HostingV1BackupsStartedBackupRestoreResource from a dict
hosting_v1_backups_started_backup_restore_resource_from_dict = HostingV1BackupsStartedBackupRestoreResource.from_dict(hosting_v1_backups_started_backup_restore_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


