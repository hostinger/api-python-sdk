# WordPressV1InstallationsCheckIsValidRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**software_ids** | **List[str]** | WordPress installation (software) identifiers to check. | 
**force** | **bool** | Run a fresh check of WordPress core instead of using the cached result. Set to true when troubleshooting, because the cached result can be outdated. | [optional] [default to False]

## Example

```python
from hostinger_api.models.word_press_v1_installations_check_is_valid_request import WordPressV1InstallationsCheckIsValidRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WordPressV1InstallationsCheckIsValidRequest from a JSON string
word_press_v1_installations_check_is_valid_request_instance = WordPressV1InstallationsCheckIsValidRequest.from_json(json)
# print the JSON string representation of the object
print(WordPressV1InstallationsCheckIsValidRequest.to_json())

# convert the object into a dict
word_press_v1_installations_check_is_valid_request_dict = word_press_v1_installations_check_is_valid_request_instance.to_dict()
# create an instance of WordPressV1InstallationsCheckIsValidRequest from a dict
word_press_v1_installations_check_is_valid_request_from_dict = WordPressV1InstallationsCheckIsValidRequest.from_dict(word_press_v1_installations_check_is_valid_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


