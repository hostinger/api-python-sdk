# AgencyHostingListWebsiteSSHKeysV1200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[AgencyHostingV1WebsitesRemoteAccessSshKeyResource]**](AgencyHostingV1WebsitesRemoteAccessSshKeyResource.md) | Array of [&#x60;AgencyHosting.V1.Websites.RemoteAccess.SshKeyResource&#x60;](#model/agencyhostingv1websitesremoteaccesssshkeyresource) | [optional] 
**meta** | [**CommonSchemaPaginationMetaSchema**](CommonSchemaPaginationMetaSchema.md) |  | [optional] 

## Example

```python
from hostinger_api.models.agency_hosting_list_website_ssh_keys_v1200_response import AgencyHostingListWebsiteSSHKeysV1200Response

# TODO update the JSON string below
json = "{}"
# create an instance of AgencyHostingListWebsiteSSHKeysV1200Response from a JSON string
agency_hosting_list_website_ssh_keys_v1200_response_instance = AgencyHostingListWebsiteSSHKeysV1200Response.from_json(json)
# print the JSON string representation of the object
print(AgencyHostingListWebsiteSSHKeysV1200Response.to_json())

# convert the object into a dict
agency_hosting_list_website_ssh_keys_v1200_response_dict = agency_hosting_list_website_ssh_keys_v1200_response_instance.to_dict()
# create an instance of AgencyHostingListWebsiteSSHKeysV1200Response from a dict
agency_hosting_list_website_ssh_keys_v1200_response_from_dict = AgencyHostingListWebsiteSSHKeysV1200Response.from_dict(agency_hosting_list_website_ssh_keys_v1200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


