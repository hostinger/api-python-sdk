# HostingV1SshAddSshKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name for the key, unique within the hosting account (compared without case). | 
**public_key** | **str** | SSH public key in OpenSSH format on one line, as in a &#x60;.pub&#x60; file: ssh-ed25519, ecdsa-sha2-nistp256 or ssh-rsa of at least 3072 bits. Never send a private key. | 

## Example

```python
from hostinger_api.models.hosting_v1_ssh_add_ssh_key_request import HostingV1SshAddSshKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1SshAddSshKeyRequest from a JSON string
hosting_v1_ssh_add_ssh_key_request_instance = HostingV1SshAddSshKeyRequest.from_json(json)
# print the JSON string representation of the object
print(HostingV1SshAddSshKeyRequest.to_json())

# convert the object into a dict
hosting_v1_ssh_add_ssh_key_request_dict = hosting_v1_ssh_add_ssh_key_request_instance.to_dict()
# create an instance of HostingV1SshAddSshKeyRequest from a dict
hosting_v1_ssh_add_ssh_key_request_from_dict = HostingV1SshAddSshKeyRequest.from_dict(hosting_v1_ssh_add_ssh_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


