# HorizonsV1WebsitesStartWebsiteDownloadRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** | Which version of the website to download: &#x60;live&#x60; for the published website, &#x60;test&#x60; for the preview in Hostinger AI Builder. Downloading &#x60;test&#x60; stops the preview while it is backed up. | 
**backup_id** | **str** | Download this Live daily backup instead of the website as it is now: an &#x60;id&#x60; from the &#x60;List website backups&#x60; tool. Only with &#x60;version&#x60; &#x60;live&#x60;. | [optional] 

## Example

```python
from hostinger_api.models.horizons_v1_websites_start_website_download_request import HorizonsV1WebsitesStartWebsiteDownloadRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HorizonsV1WebsitesStartWebsiteDownloadRequest from a JSON string
horizons_v1_websites_start_website_download_request_instance = HorizonsV1WebsitesStartWebsiteDownloadRequest.from_json(json)
# print the JSON string representation of the object
print(HorizonsV1WebsitesStartWebsiteDownloadRequest.to_json())

# convert the object into a dict
horizons_v1_websites_start_website_download_request_dict = horizons_v1_websites_start_website_download_request_instance.to_dict()
# create an instance of HorizonsV1WebsitesStartWebsiteDownloadRequest from a dict
horizons_v1_websites_start_website_download_request_from_dict = HorizonsV1WebsitesStartWebsiteDownloadRequest.from_dict(horizons_v1_websites_start_website_download_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


