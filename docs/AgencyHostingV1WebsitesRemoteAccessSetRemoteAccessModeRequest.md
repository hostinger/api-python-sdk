# AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mode** | **str** | &#x60;off&#x60; closes SSH and SFTP, &#x60;sftp_only&#x60; allows file transfer only, &#x60;ssh_and_sftp&#x60; allows shell and file transfer. | 

## Example

```python
from hostinger_api.models.agency_hosting_v1_websites_remote_access_set_remote_access_mode_request import AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest from a JSON string
agency_hosting_v1_websites_remote_access_set_remote_access_mode_request_instance = AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest.from_json(json)
# print the JSON string representation of the object
print(AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest.to_json())

# convert the object into a dict
agency_hosting_v1_websites_remote_access_set_remote_access_mode_request_dict = agency_hosting_v1_websites_remote_access_set_remote_access_mode_request_instance.to_dict()
# create an instance of AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest from a dict
agency_hosting_v1_websites_remote_access_set_remote_access_mode_request_from_dict = AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest.from_dict(agency_hosting_v1_websites_remote_access_set_remote_access_mode_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


