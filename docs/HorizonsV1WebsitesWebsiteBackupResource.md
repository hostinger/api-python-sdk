# HorizonsV1WebsitesWebsiteBackupResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The backup ID, a 64-character hex string, to pass as &#x60;backup_id&#x60; to the &#x60;Start website download&#x60; tool | 
**created_at** | **datetime** | When the backup was taken | 
**size_bytes** | **int** | Size of the backed up files in bytes, not of the downloaded archive, or null when unknown | 

## Example

```python
from hostinger_api.models.horizons_v1_websites_website_backup_resource import HorizonsV1WebsitesWebsiteBackupResource

# TODO update the JSON string below
json = "{}"
# create an instance of HorizonsV1WebsitesWebsiteBackupResource from a JSON string
horizons_v1_websites_website_backup_resource_instance = HorizonsV1WebsitesWebsiteBackupResource.from_json(json)
# print the JSON string representation of the object
print(HorizonsV1WebsitesWebsiteBackupResource.to_json())

# convert the object into a dict
horizons_v1_websites_website_backup_resource_dict = horizons_v1_websites_website_backup_resource_instance.to_dict()
# create an instance of HorizonsV1WebsitesWebsiteBackupResource from a dict
horizons_v1_websites_website_backup_resource_from_dict = HorizonsV1WebsitesWebsiteBackupResource.from_dict(horizons_v1_websites_website_backup_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


