# hostinger_api.DNSZoneApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_dns_record_v1**](DNSZoneApi.md#add_dns_record_v1) | **POST** /api/dns/v1/zones/{domain}/records | Add DNS record
[**delete_dns_records_v1**](DNSZoneApi.md#delete_dns_records_v1) | **DELETE** /api/dns/v1/zones/{domain} | Delete DNS records
[**get_dns_records_v1**](DNSZoneApi.md#get_dns_records_v1) | **GET** /api/dns/v1/zones/{domain} | Get DNS records
[**reset_dns_records_v1**](DNSZoneApi.md#reset_dns_records_v1) | **POST** /api/dns/v1/zones/{domain}/reset | Reset DNS records
[**update_dns_records_v1**](DNSZoneApi.md#update_dns_records_v1) | **PUT** /api/dns/v1/zones/{domain} | Update DNS records
[**update_one_dns_record_v1**](DNSZoneApi.md#update_one_dns_record_v1) | **PATCH** /api/dns/v1/zones/{domain}/records | Update one DNS record
[**validate_dns_records_v1**](DNSZoneApi.md#validate_dns_records_v1) | **POST** /api/dns/v1/zones/{domain}/validate | Validate DNS records


# **add_dns_record_v1**
> CommonSuccessEmptyResource add_dns_record_v1(domain, dnsv1_zone_record_store_request)

Add DNS record

Add one DNS record to the selected domain.

This endpoint only adds. Other values with the same name and type (for example SPF and verification
`TXT` records at `@`) are kept. `name` may be `@`, a subdomain such as `www`, or the full name
(`www.example.com`), in any letter case.

All values with the same name and type share one TTL: `ttl`, when given, changes it for all of them;
when omitted, the existing TTL is kept (a new name and type gets the default TTL for its type).

Adding a mail record (`MX`, or an SPF or DKIM `TXT`) to a domain without real mail records also removes
the placeholder anti-spoofing records Hostinger adds to such domains (a null `MX` and a reject-all SPF
and DMARC), because they would block the new mail setup.

The domain must have a DNS zone at Hostinger. If it has none, for example because its DNS is hosted
by another provider, the response is `404` and nothing changes.

To change one existing value, use the update one DNS record endpoint. To remove one, use the
delete DNS records endpoint with `content`.

Use this endpoint to add a record such as a verification `TXT`, an `MX` or a subdomain `A` record.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.dnsv1_zone_record_store_request import DNSV1ZoneRecordStoreRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DNSZoneApi(api_client)
    domain = 'mydomain.tld' # str | Domain name
    dnsv1_zone_record_store_request = hostinger_api.DNSV1ZoneRecordStoreRequest() # DNSV1ZoneRecordStoreRequest | 

    try:
        # Add DNS record
        api_response = api_instance.add_dns_record_v1(domain, dnsv1_zone_record_store_request)
        print("The response of DNSZoneApi->add_dns_record_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSZoneApi->add_dns_record_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**| Domain name | 
 **dnsv1_zone_record_store_request** | [**DNSV1ZoneRecordStoreRequest**](DNSV1ZoneRecordStoreRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_dns_records_v1**
> CommonSuccessEmptyResource delete_dns_records_v1(domain, dnsv1_zone_destroy_request)

Delete DNS records

Delete DNS records for the selected domain.

Each filter selects records by `name` and `type`. Add `content` to delete only the one record with
that value and keep the others; it is matched like in the update one DNS record endpoint, and if no
record matches a filter's `content`, nothing is deleted and the response is `404`. If a disabled value
would stay in a set that loses a value this way, nothing is deleted and the response is `409`, because
deleting would enable it; change it in hPanel first. Without `content`,
every record with that name and type is deleted, for example all `TXT` records at `@`, including SPF
and verification records.
Multiple filters can be provided with single request.

To change one value instead of deleting it, use the update one DNS record endpoint.

Use this endpoint to remove specific DNS records from domains.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.dnsv1_zone_destroy_request import DNSV1ZoneDestroyRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DNSZoneApi(api_client)
    domain = 'mydomain.tld' # str | Domain name
    dnsv1_zone_destroy_request = hostinger_api.DNSV1ZoneDestroyRequest() # DNSV1ZoneDestroyRequest | 

    try:
        # Delete DNS records
        api_response = api_instance.delete_dns_records_v1(domain, dnsv1_zone_destroy_request)
        print("The response of DNSZoneApi->delete_dns_records_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSZoneApi->delete_dns_records_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**| Domain name | 
 **dnsv1_zone_destroy_request** | [**DNSV1ZoneDestroyRequest**](DNSV1ZoneDestroyRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_dns_records_v1**
> List[DNSV1ZoneRecordResource] get_dns_records_v1(domain)

Get DNS records

Retrieve DNS zone records for a specific domain.

Use this endpoint to view current DNS configuration for domain management.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.dnsv1_zone_record_resource import DNSV1ZoneRecordResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DNSZoneApi(api_client)
    domain = 'mydomain.tld' # str | Domain name

    try:
        # Get DNS records
        api_response = api_instance.get_dns_records_v1(domain)
        print("The response of DNSZoneApi->get_dns_records_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSZoneApi->get_dns_records_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**| Domain name | 

### Return type

[**List[DNSV1ZoneRecordResource]**](DNSV1ZoneRecordResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reset_dns_records_v1**
> CommonSuccessEmptyResource reset_dns_records_v1(domain, dnsv1_zone_reset_request)

Reset DNS records

Reset DNS zone to the default records.

Use this endpoint to restore domain DNS to original configuration.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.dnsv1_zone_reset_request import DNSV1ZoneResetRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DNSZoneApi(api_client)
    domain = 'mydomain.tld' # str | Domain name
    dnsv1_zone_reset_request = hostinger_api.DNSV1ZoneResetRequest() # DNSV1ZoneResetRequest | 

    try:
        # Reset DNS records
        api_response = api_instance.reset_dns_records_v1(domain, dnsv1_zone_reset_request)
        print("The response of DNSZoneApi->reset_dns_records_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSZoneApi->reset_dns_records_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**| Domain name | 
 **dnsv1_zone_reset_request** | [**DNSV1ZoneResetRequest**](DNSV1ZoneResetRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_dns_records_v1**
> CommonSuccessEmptyResource update_dns_records_v1(domain, dnsv1_zone_update_request)

Update DNS records

Deprecated: to add a record use the add DNS record endpoint, to change one value use the update one
DNS record endpoint, to remove one value use the delete DNS records endpoint with `content`.

Update DNS records for the selected domain.

Using `overwrite = true` will replace existing records with the provided ones. 
Otherwise existing records will be updated and new records will be added.

Use this endpoint to modify domain DNS configuration.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.dnsv1_zone_update_request import DNSV1ZoneUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DNSZoneApi(api_client)
    domain = 'mydomain.tld' # str | Domain name
    dnsv1_zone_update_request = hostinger_api.DNSV1ZoneUpdateRequest() # DNSV1ZoneUpdateRequest | 

    try:
        # Update DNS records
        api_response = api_instance.update_dns_records_v1(domain, dnsv1_zone_update_request)
        print("The response of DNSZoneApi->update_dns_records_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSZoneApi->update_dns_records_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**| Domain name | 
 **dnsv1_zone_update_request** | [**DNSV1ZoneUpdateRequest**](DNSV1ZoneUpdateRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_one_dns_record_v1**
> CommonSuccessEmptyResource update_one_dns_record_v1(domain, dnsv1_zone_record_update_request)

Update one DNS record

Replace the value of exactly one DNS record of the selected domain.

The record is found by `name`, `type` and its current value in `content`, and its value is replaced
with `new_content`. Every other value with the same name and type is kept. If no record matches,
nothing changes and the response is `404`. `content` is matched the way the zone records list shows
it; a trailing dot on `CNAME`, `MX`, `NS` and `SRV` targets and quotes around `TXT` values are optional,
and names and targets are compared in any letter case (`TXT` text is compared exactly).

If any value with this name and type is disabled, the response is `409` and nothing changes, because
writing the set back would enable it. Change such records with the update DNS records endpoint.

The record set is read and then written back, which is not atomic: a change made to the same
name and type in between is overwritten. Do not change the same name and type in parallel.

To add a value, use the add DNS record endpoint. To remove one, use the delete DNS records endpoint
with `content`.

Use this endpoint to change one record, such as an `A` record's IP address or one `TXT` value.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.dnsv1_zone_record_update_request import DNSV1ZoneRecordUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DNSZoneApi(api_client)
    domain = 'mydomain.tld' # str | Domain name
    dnsv1_zone_record_update_request = hostinger_api.DNSV1ZoneRecordUpdateRequest() # DNSV1ZoneRecordUpdateRequest | 

    try:
        # Update one DNS record
        api_response = api_instance.update_one_dns_record_v1(domain, dnsv1_zone_record_update_request)
        print("The response of DNSZoneApi->update_one_dns_record_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSZoneApi->update_one_dns_record_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**| Domain name | 
 **dnsv1_zone_record_update_request** | [**DNSV1ZoneRecordUpdateRequest**](DNSV1ZoneRecordUpdateRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_dns_records_v1**
> CommonSuccessEmptyResource validate_dns_records_v1(domain, dnsv1_zone_update_request)

Validate DNS records

Validate DNS records prior to update for the selected domain.

If the validation is successful, the response will contain `200 Success` code.
If there is validation error, the response will fail with `422 Validation error` code.

Use this endpoint to verify DNS record validity before applying changes.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.common_success_empty_resource import CommonSuccessEmptyResource
from hostinger_api.models.dnsv1_zone_update_request import DNSV1ZoneUpdateRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.DNSZoneApi(api_client)
    domain = 'mydomain.tld' # str | Domain name
    dnsv1_zone_update_request = hostinger_api.DNSV1ZoneUpdateRequest() # DNSV1ZoneUpdateRequest | 

    try:
        # Validate DNS records
        api_response = api_instance.validate_dns_records_v1(domain, dnsv1_zone_update_request)
        print("The response of DNSZoneApi->validate_dns_records_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DNSZoneApi->validate_dns_records_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**| Domain name | 
 **dnsv1_zone_update_request** | [**DNSV1ZoneUpdateRequest**](DNSV1ZoneUpdateRequest.md)|  | 

### Return type

[**CommonSuccessEmptyResource**](CommonSuccessEmptyResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**422** | Validation error response |  -  |
**401** | Unauthenticated response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

