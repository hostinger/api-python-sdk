# HostingV1BackupsBackupSnapshotResource

One snapshot of an account backup: the files of the account or one database.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **str** | ID of the backup the snapshot belongs to; pass it with &#x60;snapshot_id&#x60; to restore from the snapshot | 
**snapshot_id** | **str** | ID of the snapshot within its backup; pass it with &#x60;archive_id&#x60; to restore from the snapshot | 
**name** | **str** | Snapshot file name. For a &#x60;databases&#x60; snapshot it starts with the database name. | 
**type** | **str** | What the snapshot holds: &#x60;files&#x60; (the files of the account) or &#x60;databases&#x60; (one database) | 
**origin** | **str** | Whether the backup of the snapshot was made on schedule or requested manually | 
**created_at** | **datetime** | When the snapshot was taken | 
**size_bytes** | **int** | Size of the data the snapshot was taken from, in bytes; &#x60;null&#x60; when it is zero or not known | 

## Example

```python
from hostinger_api.models.hosting_v1_backups_backup_snapshot_resource import HostingV1BackupsBackupSnapshotResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1BackupsBackupSnapshotResource from a JSON string
hosting_v1_backups_backup_snapshot_resource_instance = HostingV1BackupsBackupSnapshotResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1BackupsBackupSnapshotResource.to_json())

# convert the object into a dict
hosting_v1_backups_backup_snapshot_resource_dict = hosting_v1_backups_backup_snapshot_resource_instance.to_dict()
# create an instance of HostingV1BackupsBackupSnapshotResource from a dict
hosting_v1_backups_backup_snapshot_resource_from_dict = HostingV1BackupsBackupSnapshotResource.from_dict(hosting_v1_backups_backup_snapshot_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


