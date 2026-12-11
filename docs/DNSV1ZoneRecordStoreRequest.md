# DNSV1ZoneRecordStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the record: &#x60;@&#x60; for the domain itself, or a subdomain such as &#x60;www&#x60;. The full name (&#x60;www.example.com&#x60;) also works | 
**type** | **str** | Type of the record | 
**content** | **str** | Value of the record to add, e.g. an IP address for &#x60;A&#x60; or the text for &#x60;TXT&#x60; | 
**ttl** | **int** | TTL (Time-To-Live) in seconds for every value of this name and type. Kept when omitted | [optional] 

## Example

```python
from hostinger_api.models.dnsv1_zone_record_store_request import DNSV1ZoneRecordStoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DNSV1ZoneRecordStoreRequest from a JSON string
dnsv1_zone_record_store_request_instance = DNSV1ZoneRecordStoreRequest.from_json(json)
# print the JSON string representation of the object
print(DNSV1ZoneRecordStoreRequest.to_json())

# convert the object into a dict
dnsv1_zone_record_store_request_dict = dnsv1_zone_record_store_request_instance.to_dict()
# create an instance of DNSV1ZoneRecordStoreRequest from a dict
dnsv1_zone_record_store_request_from_dict = DNSV1ZoneRecordStoreRequest.from_dict(dnsv1_zone_record_store_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


