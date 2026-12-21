# AgencyHostingV1WebsitesRemoteAccessSshKeyResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Unique identifier of the key. Pass it to &#x60;Delete website SSH key&#x60;. | 
**name** | **str** | Name of the key, unique within the website | 
**fingerprint** | **str** | SHA256 fingerprint of the public key | 
**created_at** | **datetime** | When the key was added | 

## Example

```python
from hostinger_api.models.agency_hosting_v1_websites_remote_access_ssh_key_resource import AgencyHostingV1WebsitesRemoteAccessSshKeyResource

# TODO update the JSON string below
json = "{}"
# create an instance of AgencyHostingV1WebsitesRemoteAccessSshKeyResource from a JSON string
agency_hosting_v1_websites_remote_access_ssh_key_resource_instance = AgencyHostingV1WebsitesRemoteAccessSshKeyResource.from_json(json)
# print the JSON string representation of the object
print(AgencyHostingV1WebsitesRemoteAccessSshKeyResource.to_json())

# convert the object into a dict
agency_hosting_v1_websites_remote_access_ssh_key_resource_dict = agency_hosting_v1_websites_remote_access_ssh_key_resource_instance.to_dict()
# create an instance of AgencyHostingV1WebsitesRemoteAccessSshKeyResource from a dict
agency_hosting_v1_websites_remote_access_ssh_key_resource_from_dict = AgencyHostingV1WebsitesRemoteAccessSshKeyResource.from_dict(agency_hosting_v1_websites_remote_access_ssh_key_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


