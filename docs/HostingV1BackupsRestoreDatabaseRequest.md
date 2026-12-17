# HostingV1BackupsRestoreDatabaseRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **str** | &#x60;archive_id&#x60; of a &#x60;databases&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | 
**snapshot_id** | **str** | &#x60;snapshot_id&#x60; of the same &#x60;databases&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | 
**database_name** | **str** | Database stored in the snapshot: the snapshot &#x60;name&#x60; up to its first dot, e.g. &#x60;u123456789_wordpress&#x60; for &#x60;u123456789_wordpress.20261104194506.sql.gz&#x60; | 

## Example

```python
from hostinger_api.models.hosting_v1_backups_restore_database_request import HostingV1BackupsRestoreDatabaseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1BackupsRestoreDatabaseRequest from a JSON string
hosting_v1_backups_restore_database_request_instance = HostingV1BackupsRestoreDatabaseRequest.from_json(json)
# print the JSON string representation of the object
print(HostingV1BackupsRestoreDatabaseRequest.to_json())

# convert the object into a dict
hosting_v1_backups_restore_database_request_dict = hosting_v1_backups_restore_database_request_instance.to_dict()
# create an instance of HostingV1BackupsRestoreDatabaseRequest from a dict
hosting_v1_backups_restore_database_request_from_dict = HostingV1BackupsRestoreDatabaseRequest.from_dict(hosting_v1_backups_restore_database_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


