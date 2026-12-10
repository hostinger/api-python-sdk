# ManagedAppsV1SnapshotSnapshotResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Snapshot ID | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**expires_at** | **datetime** | When the snapshot is deleted, one day after it was taken | [optional] 

## Example

```python
from hostinger_api.models.managed_apps_v1_snapshot_snapshot_resource import ManagedAppsV1SnapshotSnapshotResource

# TODO update the JSON string below
json = "{}"
# create an instance of ManagedAppsV1SnapshotSnapshotResource from a JSON string
managed_apps_v1_snapshot_snapshot_resource_instance = ManagedAppsV1SnapshotSnapshotResource.from_json(json)
# print the JSON string representation of the object
print(ManagedAppsV1SnapshotSnapshotResource.to_json())

# convert the object into a dict
managed_apps_v1_snapshot_snapshot_resource_dict = managed_apps_v1_snapshot_snapshot_resource_instance.to_dict()
# create an instance of ManagedAppsV1SnapshotSnapshotResource from a dict
managed_apps_v1_snapshot_snapshot_resource_from_dict = ManagedAppsV1SnapshotSnapshotResource.from_dict(managed_apps_v1_snapshot_snapshot_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


