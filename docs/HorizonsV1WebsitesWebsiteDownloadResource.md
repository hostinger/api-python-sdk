# HorizonsV1WebsitesWebsiteDownloadResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** | &#x60;live&#x60; for the published website, &#x60;test&#x60; for the preview | 
**status** | **str** | &#x60;preparing&#x60; while the archive is being made, then &#x60;ready&#x60; with a &#x60;url&#x60;, or &#x60;failed&#x60; with an &#x60;error_code&#x60; | 
**step** | **str** | While &#x60;preparing&#x60;: &#x60;backing_up&#x60; the website, then &#x60;preparing_archive&#x60;. Null otherwise. | 
**started_at** | **datetime** | When the download was started | 
**url** | **str** | Link to the &#x60;.tar.gz&#x60; archive of the project, set once &#x60;ready&#x60;. It needs no login: anyone who has it can download the website&#39;s code, its &#x60;.env&#x60; secrets and its database data until &#x60;expires_at&#x60;. | 
**size_bytes** | **int** | Size of the archive in bytes, set once &#x60;ready&#x60; | 
**expires_at** | **datetime** | When the &#x60;url&#x60; stops working, set once &#x60;ready&#x60; | 
**error_code** | **str** | Why the download &#x60;failed&#x60;, or null. &#x60;backup_busy&#x60;: the website was busy being backed up, and starting the download again in a few minutes may work. &#x60;project_download_failed&#x60;: anything else. | 
**backup_id** | **str** | The daily backup being downloaded, or null when the download took its own backup | 
**backup_created_at** | **datetime** | When the backup being downloaded was taken, or null | 

## Example

```python
from hostinger_api.models.horizons_v1_websites_website_download_resource import HorizonsV1WebsitesWebsiteDownloadResource

# TODO update the JSON string below
json = "{}"
# create an instance of HorizonsV1WebsitesWebsiteDownloadResource from a JSON string
horizons_v1_websites_website_download_resource_instance = HorizonsV1WebsitesWebsiteDownloadResource.from_json(json)
# print the JSON string representation of the object
print(HorizonsV1WebsitesWebsiteDownloadResource.to_json())

# convert the object into a dict
horizons_v1_websites_website_download_resource_dict = horizons_v1_websites_website_download_resource_instance.to_dict()
# create an instance of HorizonsV1WebsitesWebsiteDownloadResource from a dict
horizons_v1_websites_website_download_resource_from_dict = HorizonsV1WebsitesWebsiteDownloadResource.from_dict(horizons_v1_websites_website_download_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


