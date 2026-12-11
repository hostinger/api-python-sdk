# WordPressV1InstallationsSiteUrlResource

Addresses a WordPress installation is set to use.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site_url** | **str** | Address the WordPress core files are served from (the &#x60;siteurl&#x60; option). &#x60;null&#x60; when the option holds no valid URL. | 
**home** | **str** | Address visitors open the site at (the &#x60;home&#x60; option). &#x60;null&#x60; when the option holds no valid URL. | 

## Example

```python
from hostinger_api.models.word_press_v1_installations_site_url_resource import WordPressV1InstallationsSiteUrlResource

# TODO update the JSON string below
json = "{}"
# create an instance of WordPressV1InstallationsSiteUrlResource from a JSON string
word_press_v1_installations_site_url_resource_instance = WordPressV1InstallationsSiteUrlResource.from_json(json)
# print the JSON string representation of the object
print(WordPressV1InstallationsSiteUrlResource.to_json())

# convert the object into a dict
word_press_v1_installations_site_url_resource_dict = word_press_v1_installations_site_url_resource_instance.to_dict()
# create an instance of WordPressV1InstallationsSiteUrlResource from a dict
word_press_v1_installations_site_url_resource_from_dict = WordPressV1InstallationsSiteUrlResource.from_dict(word_press_v1_installations_site_url_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


