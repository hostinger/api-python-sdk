# AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name for the key, unique within the website. | 
**public_key** | **str** | SSH public key in OpenSSH format on one line, as in a &#x60;.pub&#x60; file: ssh-ed25519, ecdsa-sha2-nistp256 or ssh-rsa of at least 3072 bits. Never send a private key. | 

## Example

```python
from hostinger_api.models.agency_hosting_v1_websites_remote_access_add_ssh_key_request import AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest from a JSON string
agency_hosting_v1_websites_remote_access_add_ssh_key_request_instance = AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest.from_json(json)
# print the JSON string representation of the object
print(AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest.to_json())

# convert the object into a dict
agency_hosting_v1_websites_remote_access_add_ssh_key_request_dict = agency_hosting_v1_websites_remote_access_add_ssh_key_request_instance.to_dict()
# create an instance of AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest from a dict
agency_hosting_v1_websites_remote_access_add_ssh_key_request_from_dict = AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest.from_dict(agency_hosting_v1_websites_remote_access_add_ssh_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


