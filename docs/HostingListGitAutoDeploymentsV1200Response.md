# HostingListGitAutoDeploymentsV1200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[HostingV1GitGitAutoDeploymentResource]**](HostingV1GitGitAutoDeploymentResource.md) | Array of [&#x60;Hosting.V1.Git.GitAutoDeploymentResource&#x60;](#model/hostingv1gitgitautodeploymentresource) | [optional] 
**meta** | [**CommonSchemaPaginationMetaSchema**](CommonSchemaPaginationMetaSchema.md) |  | [optional] 

## Example

```python
from hostinger_api.models.hosting_list_git_auto_deployments_v1200_response import HostingListGitAutoDeploymentsV1200Response

# TODO update the JSON string below
json = "{}"
# create an instance of HostingListGitAutoDeploymentsV1200Response from a JSON string
hosting_list_git_auto_deployments_v1200_response_instance = HostingListGitAutoDeploymentsV1200Response.from_json(json)
# print the JSON string representation of the object
print(HostingListGitAutoDeploymentsV1200Response.to_json())

# convert the object into a dict
hosting_list_git_auto_deployments_v1200_response_dict = hosting_list_git_auto_deployments_v1200_response_instance.to_dict()
# create an instance of HostingListGitAutoDeploymentsV1200Response from a dict
hosting_list_git_auto_deployments_v1200_response_from_dict = HostingListGitAutoDeploymentsV1200Response.from_dict(hosting_list_git_auto_deployments_v1200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


