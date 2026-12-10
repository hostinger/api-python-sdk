# HorizonsV1WebsitesCurrentWebsiteDownloadResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download** | [**HorizonsV1WebsitesWebsiteDownloadResource**](HorizonsV1WebsitesWebsiteDownloadResource.md) |  | 
**next_live_download_at** | **datetime** | When a new Live download of the website as it is now can be started, or null when it can be started now. Downloads of a daily backup are not limited. | 

## Example

```python
from hostinger_api.models.horizons_v1_websites_current_website_download_resource import HorizonsV1WebsitesCurrentWebsiteDownloadResource

# TODO update the JSON string below
json = "{}"
# create an instance of HorizonsV1WebsitesCurrentWebsiteDownloadResource from a JSON string
horizons_v1_websites_current_website_download_resource_instance = HorizonsV1WebsitesCurrentWebsiteDownloadResource.from_json(json)
# print the JSON string representation of the object
print(HorizonsV1WebsitesCurrentWebsiteDownloadResource.to_json())

# convert the object into a dict
horizons_v1_websites_current_website_download_resource_dict = horizons_v1_websites_current_website_download_resource_instance.to_dict()
# create an instance of HorizonsV1WebsitesCurrentWebsiteDownloadResource from a dict
horizons_v1_websites_current_website_download_resource_from_dict = HorizonsV1WebsitesCurrentWebsiteDownloadResource.from_dict(horizons_v1_websites_current_website_download_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


