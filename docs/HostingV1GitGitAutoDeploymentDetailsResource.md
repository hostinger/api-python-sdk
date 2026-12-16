# HostingV1GitGitAutoDeploymentDetailsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | **str** | Repository owner login | 
**repository** | **str** | Repository name | 
**branch** | **str** | Deployed branch | 
**installation_uuid** | **str** | Git installation the repository was accessed through | 
**commit** | [**HostingV1GitGitCommitResource**](HostingV1GitGitCommitResource.md) |  | 
**directory** | **str** | Directory under the document root the repository was deployed into; empty for the document root itself | 
**source_directory** | **str** | Folder of the repository that was deployed; empty for the repository root | [optional] 

## Example

```python
from hostinger_api.models.hosting_v1_git_git_auto_deployment_details_resource import HostingV1GitGitAutoDeploymentDetailsResource

# TODO update the JSON string below
json = "{}"
# create an instance of HostingV1GitGitAutoDeploymentDetailsResource from a JSON string
hosting_v1_git_git_auto_deployment_details_resource_instance = HostingV1GitGitAutoDeploymentDetailsResource.from_json(json)
# print the JSON string representation of the object
print(HostingV1GitGitAutoDeploymentDetailsResource.to_json())

# convert the object into a dict
hosting_v1_git_git_auto_deployment_details_resource_dict = hosting_v1_git_git_auto_deployment_details_resource_instance.to_dict()
# create an instance of HostingV1GitGitAutoDeploymentDetailsResource from a dict
hosting_v1_git_git_auto_deployment_details_resource_from_dict = HostingV1GitGitAutoDeploymentDetailsResource.from_dict(hosting_v1_git_git_auto_deployment_details_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


