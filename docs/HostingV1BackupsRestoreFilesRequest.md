# HostingV1BackupsRestoreFilesRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **str** | &#x60;archive_id&#x60; of a &#x60;files&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | 
**snapshot_id** | **str** | &#x60;snapshot_id&#x60; of the same &#x60;files&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | 
**paths** | **List[str]** | Files and directories to restore. Each path starts with the account username followed by &#x60;/&#x60;, directories end with &#x60;/&#x60;, and no path contains &#x60;..&#x60;. | 

## Example

```python
from hostinger_api.models.hosting_v1_backups_restore_files_request import HostingV1BackupsRestoreFilesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1BackupsRestoreFilesRequest from a JSON string
hosting_v1_backups_restore_files_request_instance = HostingV1BackupsRestoreFilesRequest.from_json(json)
# print the JSON string representation of the object
print(HostingV1BackupsRestoreFilesRequest.to_json())

# convert the object into a dict
hosting_v1_backups_restore_files_request_dict = hosting_v1_backups_restore_files_request_instance.to_dict()
# create an instance of HostingV1BackupsRestoreFilesRequest from a dict
hosting_v1_backups_restore_files_request_from_dict = HostingV1BackupsRestoreFilesRequest.from_dict(hosting_v1_backups_restore_files_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


