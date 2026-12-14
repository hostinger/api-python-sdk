# hostinger_api.EcommerceOrdersApi

All URIs are relative to *https://developers.hostinger.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_an_order_v1**](EcommerceOrdersApi.md#cancel_an_order_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/cancel | Cancel an order
[**create_order_downloads_link_v1**](EcommerceOrdersApi.md#create_order_downloads_link_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/downloads-link | Create order downloads link
[**email_invoice_archive_v1**](EcommerceOrdersApi.md#email_invoice_archive_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/invoices/exports | Email invoice archive
[**fulfil_an_order_v1**](EcommerceOrdersApi.md#fulfil_an_order_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/fulfill | Fulfil an order
[**list_order_invoices_v1**](EcommerceOrdersApi.md#list_order_invoices_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/invoices | List order invoices
[**list_store_orders_v1**](EcommerceOrdersApi.md#list_store_orders_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders | List store orders
[**mark_an_order_as_refunded_v1**](EcommerceOrdersApi.md#mark_an_order_as_refunded_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/mark-refunded | Mark an order as refunded
[**resend_order_digital_products_email_v1**](EcommerceOrdersApi.md#resend_order_digital_products_email_v1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/digital-email/resend | Resend order digital products email
[**retrieve_an_order_v1**](EcommerceOrdersApi.md#retrieve_an_order_v1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders/{order_id} | Retrieve an order
[**update_order_tracking_v1**](EcommerceOrdersApi.md#update_order_tracking_v1) | **PUT** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/tracking | Update order tracking


# **cancel_an_order_v1**
> EcommerceV1OrderOrderResponseResource cancel_an_order_v1(store_id, order_id, ecommerce_v1_order_cancel_request)

Cancel an order

Cancel the order and optionally email the customer. Returns the updated order summary.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_cancel_request import EcommerceV1OrderCancelRequest
from hostinger_api.models.ecommerce_v1_order_order_response_resource import EcommerceV1OrderOrderResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store that owns the order.
    order_id = 'order_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the order to cancel.
    ecommerce_v1_order_cancel_request = hostinger_api.EcommerceV1OrderCancelRequest() # EcommerceV1OrderCancelRequest | 

    try:
        # Cancel an order
        api_response = api_instance.cancel_an_order_v1(store_id, order_id, ecommerce_v1_order_cancel_request)
        print("The response of EcommerceOrdersApi->cancel_an_order_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->cancel_an_order_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store that owns the order. | 
 **order_id** | **str**| The ID of the order to cancel. | 
 **ecommerce_v1_order_cancel_request** | [**EcommerceV1OrderCancelRequest**](EcommerceV1OrderCancelRequest.md)|  | 

### Return type

[**EcommerceV1OrderOrderResponseResource**](EcommerceV1OrderOrderResponseResource.md)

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

# **create_order_downloads_link_v1**
> EcommerceV1OrderOrderDownloadsLinkResponseResource create_order_downloads_link_v1(store_id, order_id)

Create order downloads link

Return a link to the buyer's download page for one order with digital products, to see what the
buyer sees or to paste into a reply to them. Sends nothing. The page shows the order's real state:
its files when paid, otherwise that it is not paid, refunded or canceled. Each file's download
period counts from when this link is created. The link works for one year and anyone with it can
download the files. 409 order_digital_items_missing: the order has no digital products. Errors
return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_order_downloads_link_response_resource import EcommerceV1OrderOrderDownloadsLinkResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    order_id = 'order_01K4A6J01SV40DT2NJM1H4CEV8' # str | Order ID from the orders list.

    try:
        # Create order downloads link
        api_response = api_instance.create_order_downloads_link_v1(store_id, order_id)
        print("The response of EcommerceOrdersApi->create_order_downloads_link_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->create_order_downloads_link_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **order_id** | **str**| Order ID from the orders list. | 

### Return type

[**EcommerceV1OrderOrderDownloadsLinkResponseResource**](EcommerceV1OrderOrderDownloadsLinkResponseResource.md)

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
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **email_invoice_archive_v1**
> EcommerceV1InvoiceInvoiceExportResource email_invoice_archive_v1(store_id, ecommerce_v1_invoice_export_request)

Email invoice archive

Email the store owner a link to a ZIP of the invoices the store issued from `from` to `to`
(inclusive days): the stored PDFs, cancellation documents included, and a CSV register with each
invoice's buyer and net, tax and gross per tax rate. Returns at once; the emailed link works for 48
hours. It does not return the archive or the link and emails no one but the owner. A range spans at
most 366 days and 10000 invoices. 400 codes: invoice_archive_range_too_long,
invoice_archive_no_documents, invoice_archive_too_many_documents. 409 invoice_archive_no_owner_email.
Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_invoice_export_request import EcommerceV1InvoiceExportRequest
from hostinger_api.models.ecommerce_v1_invoice_invoice_export_resource import EcommerceV1InvoiceInvoiceExportResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    ecommerce_v1_invoice_export_request = hostinger_api.EcommerceV1InvoiceExportRequest() # EcommerceV1InvoiceExportRequest | 

    try:
        # Email invoice archive
        api_response = api_instance.email_invoice_archive_v1(store_id, ecommerce_v1_invoice_export_request)
        print("The response of EcommerceOrdersApi->email_invoice_archive_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->email_invoice_archive_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **ecommerce_v1_invoice_export_request** | [**EcommerceV1InvoiceExportRequest**](EcommerceV1InvoiceExportRequest.md)|  | 

### Return type

[**EcommerceV1InvoiceInvoiceExportResource**](EcommerceV1InvoiceInvoiceExportResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fulfil_an_order_v1**
> EcommerceV1OrderOrderResponseResource fulfil_an_order_v1(store_id, order_id, ecommerce_v1_order_fulfill_request)

Fulfil an order

Create a fulfilment for the order and attach tracking in one call. Omit items to fulfil
every remaining unfulfilled item. Returns the updated order summary.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_fulfill_request import EcommerceV1OrderFulfillRequest
from hostinger_api.models.ecommerce_v1_order_order_response_resource import EcommerceV1OrderOrderResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store that owns the order.
    order_id = 'order_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the order to fulfil.
    ecommerce_v1_order_fulfill_request = hostinger_api.EcommerceV1OrderFulfillRequest() # EcommerceV1OrderFulfillRequest | 

    try:
        # Fulfil an order
        api_response = api_instance.fulfil_an_order_v1(store_id, order_id, ecommerce_v1_order_fulfill_request)
        print("The response of EcommerceOrdersApi->fulfil_an_order_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->fulfil_an_order_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store that owns the order. | 
 **order_id** | **str**| The ID of the order to fulfil. | 
 **ecommerce_v1_order_fulfill_request** | [**EcommerceV1OrderFulfillRequest**](EcommerceV1OrderFulfillRequest.md)|  | 

### Return type

[**EcommerceV1OrderOrderResponseResource**](EcommerceV1OrderOrderResponseResource.md)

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

# **list_order_invoices_v1**
> EcommerceV1OrderOrderInvoiceListResource list_order_invoices_v1(store_id, order_id)

List order invoices

List the invoices issued for an order, oldest first, with each one's number, type, issue date and
cancellation date. An empty list means the order has no invoice yet. Returns no PDF and issues,
cancels or sends nothing.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_order_invoice_list_resource import EcommerceV1OrderOrderInvoiceListResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    order_id = 'order_01K4A6J01SV40DT2NJM1H4CEV8' # str | Order ID from the orders list.

    try:
        # List order invoices
        api_response = api_instance.list_order_invoices_v1(store_id, order_id)
        print("The response of EcommerceOrdersApi->list_order_invoices_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->list_order_invoices_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **order_id** | **str**| Order ID from the orders list. | 

### Return type

[**EcommerceV1OrderOrderInvoiceListResource**](EcommerceV1OrderOrderInvoiceListResource.md)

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
**404** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_store_orders_v1**
> EcommerceListStoreOrdersV1200Response list_store_orders_v1(store_id, status=status, payment_status=payment_status, fulfillment_status=fulfillment_status, email=email, display_id=display_id, q=q, created_at_from=created_at_from, created_at_to=created_at_to, page=page)

List store orders

List a store's orders newest first as summaries. Filter by status, payment or fulfilment
status, customer email, order number or a free-text query. Amounts are in the smallest
currency unit. Retrieve a single order for its line items, addresses and fulfilments.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_list_store_orders_v1200_response import EcommerceListStoreOrdersV1200Response
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store to list orders for.
    status = ['status_example'] # List[str] | Order statuses to include. (optional)
    payment_status = ['payment_status_example'] # List[str] | Payment statuses to include. A paid order is \"captured\". (optional)
    fulfillment_status = ['fulfillment_status_example'] # List[str] | Fulfilment statuses to include. (optional)
    email = 'buyer@example.com' # str | Customer email, matched exactly. (optional)
    display_id = '1042' # str | The order number the merchant and customer see. (optional)
    q = 'blue shirt' # str | Free-text search over customer name, email, order number and line items. (optional)
    created_at_from = '2026-01-01' # str | Earliest creation time to include, inclusive. Accepts a date or ISO date-time (UTC). (optional)
    created_at_to = '2026-01-31' # str | Latest creation time to include, inclusive. A bare date covers that whole day. (optional)
    page = 1 # int | Page number (optional)

    try:
        # List store orders
        api_response = api_instance.list_store_orders_v1(store_id, status=status, payment_status=payment_status, fulfillment_status=fulfillment_status, email=email, display_id=display_id, q=q, created_at_from=created_at_from, created_at_to=created_at_to, page=page)
        print("The response of EcommerceOrdersApi->list_store_orders_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->list_store_orders_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store to list orders for. | 
 **status** | [**List[str]**](str.md)| Order statuses to include. | [optional] 
 **payment_status** | [**List[str]**](str.md)| Payment statuses to include. A paid order is \&quot;captured\&quot;. | [optional] 
 **fulfillment_status** | [**List[str]**](str.md)| Fulfilment statuses to include. | [optional] 
 **email** | **str**| Customer email, matched exactly. | [optional] 
 **display_id** | **str**| The order number the merchant and customer see. | [optional] 
 **q** | **str**| Free-text search over customer name, email, order number and line items. | [optional] 
 **created_at_from** | **str**| Earliest creation time to include, inclusive. Accepts a date or ISO date-time (UTC). | [optional] 
 **created_at_to** | **str**| Latest creation time to include, inclusive. A bare date covers that whole day. | [optional] 
 **page** | **int**| Page number | [optional] 

### Return type

[**EcommerceListStoreOrdersV1200Response**](EcommerceListStoreOrdersV1200Response.md)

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

# **mark_an_order_as_refunded_v1**
> EcommerceV1OrderOrderResponseResource mark_an_order_as_refunded_v1(store_id, order_id, ecommerce_v1_order_mark_refunded_request)

Mark an order as refunded

Record a refund the store owner already made outside the store. No money moves and no email is sent.
Only open manual-payment orders flagged with `metadata.manual_refund_required` and not already
refunded are eligible (otherwise 409). Omitting `amount` refunds the remaining balance, or marks the
order refunded if the balance is zero; on a mixed order with cancelled appointments and active
lines, an appointment-cancellation flag refunds the cancelled totals less prior refunds, and any
other flag leaves the order unchanged. A full refund restores stock, discounts and gift card usage.
An amount above the refundable balance returns 400. Returns the order summary. Errors return the
upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_mark_refunded_request import EcommerceV1OrderMarkRefundedRequest
from hostinger_api.models.ecommerce_v1_order_order_response_resource import EcommerceV1OrderOrderResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    order_id = 'order_01K4A6J01SV40DT2NJM1H4CEV8' # str | Order ID from the orders list.
    ecommerce_v1_order_mark_refunded_request = hostinger_api.EcommerceV1OrderMarkRefundedRequest() # EcommerceV1OrderMarkRefundedRequest | 

    try:
        # Mark an order as refunded
        api_response = api_instance.mark_an_order_as_refunded_v1(store_id, order_id, ecommerce_v1_order_mark_refunded_request)
        print("The response of EcommerceOrdersApi->mark_an_order_as_refunded_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->mark_an_order_as_refunded_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **order_id** | **str**| Order ID from the orders list. | 
 **ecommerce_v1_order_mark_refunded_request** | [**EcommerceV1OrderMarkRefundedRequest**](EcommerceV1OrderMarkRefundedRequest.md)|  | 

### Return type

[**EcommerceV1OrderOrderResponseResource**](EcommerceV1OrderOrderResponseResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**403** | Error response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resend_order_digital_products_email_v1**
> EcommerceV1OrderOrderDigitalEmailResponseResource resend_order_digital_products_email_v1(store_id, order_id)

Resend order digital products email

Email the customer of one paid order the download links of its digital products again, with fresh
links, to the address on the order and in the language they checked out in. Sends only the digital
products email, never the order confirmation, and cannot send to another address. An email cannot be
unsent. 409 codes: order_email_missing, order_digital_items_missing, order_not_paid (unpaid,
refunded or canceled). 429 order_digital_email_resend_rate_limited: at most 5 resends per order in
10 minutes; wait instead of retrying. Returns the address the email was sent to. Errors return the
upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_order_digital_email_response_resource import EcommerceV1OrderOrderDigitalEmailResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    order_id = 'order_01K4A6J01SV40DT2NJM1H4CEV8' # str | Order ID from the orders list.

    try:
        # Resend order digital products email
        api_response = api_instance.resend_order_digital_products_email_v1(store_id, order_id)
        print("The response of EcommerceOrdersApi->resend_order_digital_products_email_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->resend_order_digital_products_email_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **order_id** | **str**| Order ID from the orders list. | 

### Return type

[**EcommerceV1OrderOrderDigitalEmailResponseResource**](EcommerceV1OrderOrderDigitalEmailResponseResource.md)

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
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**429** | Error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_an_order_v1**
> EcommerceV1OrderOrderDetailResponseResource retrieve_an_order_v1(store_id, order_id)

Retrieve an order

Retrieve one order in full: line items (each with the id the fulfil endpoint needs),
addresses, the totals breakdown and fulfilments with tracking. Amounts are in the
smallest currency unit.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_order_detail_response_resource import EcommerceV1OrderOrderDetailResponseResource
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the store that owns the order.
    order_id = 'order_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | The ID of the order to retrieve.

    try:
        # Retrieve an order
        api_response = api_instance.retrieve_an_order_v1(store_id, order_id)
        print("The response of EcommerceOrdersApi->retrieve_an_order_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->retrieve_an_order_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| The ID of the store that owns the order. | 
 **order_id** | **str**| The ID of the order to retrieve. | 

### Return type

[**EcommerceV1OrderOrderDetailResponseResource**](EcommerceV1OrderOrderDetailResponseResource.md)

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

# **update_order_tracking_v1**
> EcommerceV1OrderOrderDetailResponseResource update_order_tracking_v1(store_id, order_id, ecommerce_v1_order_update_tracking_request)

Update order tracking

Replace the tracking numbers and URLs of one fulfilment of an order. Use it to add or correct
tracking after fulfilment instead of cancelling and fulfilling again, which emails the customer a
second shipping confirmation. `tracking` is the complete list: numbers left out are removed. The
customer is emailed the new tracking unless `notify_customer` is false. Omit `fulfillment_id` unless
the order has several fulfilments that are not canceled (otherwise 409); take the ID from the order
detail `fulfillments`. Tracking that TikTok Shop, Shiprocket, Printful or a bought shipping label
supplies cannot be edited (409). Returns the updated order detail. Errors return the upstream code
in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

* Bearer Authentication (apiToken):

```python
import hostinger_api
from hostinger_api.models.ecommerce_v1_order_order_detail_response_resource import EcommerceV1OrderOrderDetailResponseResource
from hostinger_api.models.ecommerce_v1_order_update_tracking_request import EcommerceV1OrderUpdateTrackingRequest
from hostinger_api.rest import ApiException
from pprint import pprint


# Configure Bearer authorization: apiToken
configuration = hostinger_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with hostinger_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = hostinger_api.EcommerceOrdersApi(api_client)
    store_id = 'store_01J8Z5F8W9K8M4A7B3C2D1E0FG' # str | ID of the store owned by your account.
    order_id = 'order_01K4A6J01SV40DT2NJM1H4CEV8' # str | Order ID from the orders list.
    ecommerce_v1_order_update_tracking_request = hostinger_api.EcommerceV1OrderUpdateTrackingRequest() # EcommerceV1OrderUpdateTrackingRequest | 

    try:
        # Update order tracking
        api_response = api_instance.update_order_tracking_v1(store_id, order_id, ecommerce_v1_order_update_tracking_request)
        print("The response of EcommerceOrdersApi->update_order_tracking_v1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EcommerceOrdersApi->update_order_tracking_v1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store_id** | **str**| ID of the store owned by your account. | 
 **order_id** | **str**| Order ID from the orders list. | 
 **ecommerce_v1_order_update_tracking_request** | [**EcommerceV1OrderUpdateTrackingRequest**](EcommerceV1OrderUpdateTrackingRequest.md)|  | 

### Return type

[**EcommerceV1OrderOrderDetailResponseResource**](EcommerceV1OrderOrderDetailResponseResource.md)

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**400** | Error response |  -  |
**401** | Unauthenticated response |  -  |
**404** | Error response |  -  |
**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
**422** | Validation error response |  -  |
**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

