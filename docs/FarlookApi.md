# FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**batchExtract**](FarlookApi.md#batchExtract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**batchExtractWithHttpInfo**](FarlookApi.md#batchExtractWithHttpInfo) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**cancelJob**](FarlookApi.md#cancelJob) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**cancelJobWithHttpInfo**](FarlookApi.md#cancelJobWithHttpInfo) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**crawlWithHttpInfo**](FarlookApi.md#crawlWithHttpInfo) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**extractWithHttpInfo**](FarlookApi.md#extractWithHttpInfo) | **POST** /v1/extract | Turn a page into readable content |
| [**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobWithHttpInfo**](FarlookApi.md#jobWithHttpInfo) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**jobsWithHttpInfo**](FarlookApi.md#jobsWithHttpInfo) | **GET** /v1/jobs | List background jobs |
| [**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**logsWithHttpInfo**](FarlookApi.md#logsWithHttpInfo) | **GET** /v1/logs | List request logs |
| [**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**mapWithHttpInfo**](FarlookApi.md#mapWithHttpInfo) | **POST** /v1/map | Discover page and sitemap URLs |
| [**registerWebhook**](FarlookApi.md#registerWebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**registerWebhookWithHttpInfo**](FarlookApi.md#registerWebhookWithHttpInfo) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**researchWithHttpInfo**](FarlookApi.md#researchWithHttpInfo) | **POST** /v1/research | Generate a source-linked report |
| [**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**searchWithHttpInfo**](FarlookApi.md#searchWithHttpInfo) | **POST** /v1/search | Find pages across the web |
| [**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**usageWithHttpInfo**](FarlookApi.md#usageWithHttpInfo) | **GET** /v1/usage | Read your workspace balance |
| [**webhookStatus**](FarlookApi.md#webhookStatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |
| [**webhookStatusWithHttpInfo**](FarlookApi.md#webhookStatusWithHttpInfo) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |



## batchExtract

> Map202Response batchExtract(batchExtractRequest, idempotencyKey)

Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        BatchExtractRequest batchExtractRequest = new BatchExtractRequest(); // BatchExtractRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Map202Response result = apiInstance.batchExtract(batchExtractRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#batchExtract");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **batchExtractRequest** | [**BatchExtractRequest**](BatchExtractRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## batchExtractWithHttpInfo

> ApiResponse<Map202Response> batchExtract batchExtractWithHttpInfo(batchExtractRequest, idempotencyKey)

Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        BatchExtractRequest batchExtractRequest = new BatchExtractRequest(); // BatchExtractRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Map202Response> response = apiInstance.batchExtractWithHttpInfo(batchExtractRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#batchExtract");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **batchExtractRequest** | [**BatchExtractRequest**](BatchExtractRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Map202Response**](Map202Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## cancelJob

> CancelJob200Response cancelJob(id)

Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        try {
            CancelJob200Response result = apiInstance.cancelJob(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#cancelJob");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**CancelJob200Response**](CancelJob200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## cancelJobWithHttpInfo

> ApiResponse<CancelJob200Response> cancelJob cancelJobWithHttpInfo(id)

Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        try {
            ApiResponse<CancelJob200Response> response = apiInstance.cancelJobWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#cancelJob");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

ApiResponse<[**CancelJob200Response**](CancelJob200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## crawl

> Map202Response crawl(crawlRequest, idempotencyKey)

Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        CrawlRequest crawlRequest = new CrawlRequest(); // CrawlRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Map202Response result = apiInstance.crawl(crawlRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#crawl");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **crawlRequest** | [**CrawlRequest**](CrawlRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## crawlWithHttpInfo

> ApiResponse<Map202Response> crawl crawlWithHttpInfo(crawlRequest, idempotencyKey)

Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        CrawlRequest crawlRequest = new CrawlRequest(); // CrawlRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Map202Response> response = apiInstance.crawlWithHttpInfo(crawlRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#crawl");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **crawlRequest** | [**CrawlRequest**](CrawlRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Map202Response**](Map202Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## extract

> Extract200Response extract(extractRequest, idempotencyKey)

Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        ExtractRequest extractRequest = new ExtractRequest(); // ExtractRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Extract200Response result = apiInstance.extract(extractRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#extract");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **extractRequest** | [**ExtractRequest**](ExtractRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Extract200Response**](Extract200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## extractWithHttpInfo

> ApiResponse<Extract200Response> extract extractWithHttpInfo(extractRequest, idempotencyKey)

Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        ExtractRequest extractRequest = new ExtractRequest(); // ExtractRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Extract200Response> response = apiInstance.extractWithHttpInfo(extractRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#extract");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **extractRequest** | [**ExtractRequest**](ExtractRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Extract200Response**](Extract200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## job

> Map202Response job(id)

Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        try {
            Map202Response result = apiInstance.job(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#job");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**Map202Response**](Map202Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## jobWithHttpInfo

> ApiResponse<Map202Response> job jobWithHttpInfo(id)

Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        try {
            ApiResponse<Map202Response> response = apiInstance.jobWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#job");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

ApiResponse<[**Map202Response**](Map202Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## jobs

> Jobs200Response jobs(limit, cursor, type, status)

List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        Integer limit = 50; // Integer | Page size.
        String cursor = "cursor_example"; // String | Use next_cursor from the previous response. Newest records first.
        String type = "map"; // String | Filter by operation.
        String status = "pending"; // String | Filter by job status.
        try {
            Jobs200Response result = apiInstance.jobs(limit, cursor, type, status);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#jobs");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **limit** | **Integer**| Page size. | [optional] [default to 50] |
| **cursor** | **String**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **type** | **String**| Filter by operation. | [optional] [enum: map, crawl, research, batch_extract] |
| **status** | **String**| Filter by job status. | [optional] [enum: pending, running, succeeded, failed, cancelled] |

### Return type

[**Jobs200Response**](Jobs200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## jobsWithHttpInfo

> ApiResponse<Jobs200Response> jobs jobsWithHttpInfo(limit, cursor, type, status)

List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        Integer limit = 50; // Integer | Page size.
        String cursor = "cursor_example"; // String | Use next_cursor from the previous response. Newest records first.
        String type = "map"; // String | Filter by operation.
        String status = "pending"; // String | Filter by job status.
        try {
            ApiResponse<Jobs200Response> response = apiInstance.jobsWithHttpInfo(limit, cursor, type, status);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#jobs");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **limit** | **Integer**| Page size. | [optional] [default to 50] |
| **cursor** | **String**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **type** | **String**| Filter by operation. | [optional] [enum: map, crawl, research, batch_extract] |
| **status** | **String**| Filter by job status. | [optional] [enum: pending, running, succeeded, failed, cancelled] |

### Return type

ApiResponse<[**Jobs200Response**](Jobs200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## logs

> Logs200Response logs(limit, cursor, operation, statusCode)

List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        Integer limit = 50; // Integer | Page size.
        String cursor = "cursor_example"; // String | Use next_cursor from the previous response. Newest records first.
        String operation = "search_basic"; // String | Filter by billed operation.
        Integer statusCode = 56; // Integer | Filter by HTTP status.
        try {
            Logs200Response result = apiInstance.logs(limit, cursor, operation, statusCode);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#logs");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **limit** | **Integer**| Page size. | [optional] [default to 50] |
| **cursor** | **String**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **operation** | **String**| Filter by billed operation. | [optional] [enum: search_basic, search_advanced, extract, map, crawl, research, batch_extract] |
| **statusCode** | **Integer**| Filter by HTTP status. | [optional] |

### Return type

[**Logs200Response**](Logs200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## logsWithHttpInfo

> ApiResponse<Logs200Response> logs logsWithHttpInfo(limit, cursor, operation, statusCode)

List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        Integer limit = 50; // Integer | Page size.
        String cursor = "cursor_example"; // String | Use next_cursor from the previous response. Newest records first.
        String operation = "search_basic"; // String | Filter by billed operation.
        Integer statusCode = 56; // Integer | Filter by HTTP status.
        try {
            ApiResponse<Logs200Response> response = apiInstance.logsWithHttpInfo(limit, cursor, operation, statusCode);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#logs");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **limit** | **Integer**| Page size. | [optional] [default to 50] |
| **cursor** | **String**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **operation** | **String**| Filter by billed operation. | [optional] [enum: search_basic, search_advanced, extract, map, crawl, research, batch_extract] |
| **statusCode** | **Integer**| Filter by HTTP status. | [optional] |

### Return type

ApiResponse<[**Logs200Response**](Logs200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## map

> Map202Response map(mapRequest, idempotencyKey)

Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        MapRequest mapRequest = new MapRequest(); // MapRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Map202Response result = apiInstance.map(mapRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#map");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **mapRequest** | [**MapRequest**](MapRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## mapWithHttpInfo

> ApiResponse<Map202Response> map mapWithHttpInfo(mapRequest, idempotencyKey)

Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        MapRequest mapRequest = new MapRequest(); // MapRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Map202Response> response = apiInstance.mapWithHttpInfo(mapRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#map");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **mapRequest** | [**MapRequest**](MapRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Map202Response**](Map202Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## registerWebhook

> WebhookStatus200Response registerWebhook(id, registerWebhookRequest, idempotencyKey)

Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        RegisterWebhookRequest registerWebhookRequest = new RegisterWebhookRequest(); // RegisterWebhookRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            WebhookStatus200Response result = apiInstance.registerWebhook(id, registerWebhookRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#registerWebhook");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |
| **registerWebhookRequest** | [**RegisterWebhookRequest**](RegisterWebhookRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## registerWebhookWithHttpInfo

> ApiResponse<WebhookStatus200Response> registerWebhook registerWebhookWithHttpInfo(id, registerWebhookRequest, idempotencyKey)

Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        RegisterWebhookRequest registerWebhookRequest = new RegisterWebhookRequest(); // RegisterWebhookRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<WebhookStatus200Response> response = apiInstance.registerWebhookWithHttpInfo(id, registerWebhookRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#registerWebhook");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |
| **registerWebhookRequest** | [**RegisterWebhookRequest**](RegisterWebhookRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**WebhookStatus200Response**](WebhookStatus200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## research

> Map202Response research(researchRequest, idempotencyKey)

Generate a source-linked report

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        ResearchRequest researchRequest = new ResearchRequest(); // ResearchRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Map202Response result = apiInstance.research(researchRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#research");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **researchRequest** | [**ResearchRequest**](ResearchRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## researchWithHttpInfo

> ApiResponse<Map202Response> research researchWithHttpInfo(researchRequest, idempotencyKey)

Generate a source-linked report

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        ResearchRequest researchRequest = new ResearchRequest(); // ResearchRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Map202Response> response = apiInstance.researchWithHttpInfo(researchRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#research");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **researchRequest** | [**ResearchRequest**](ResearchRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Map202Response**](Map202Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## search

> Search200Response search(searchRequest, idempotencyKey)

Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        SearchRequest searchRequest = new SearchRequest(); // SearchRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Search200Response result = apiInstance.search(searchRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#search");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **searchRequest** | [**SearchRequest**](SearchRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Search200Response**](Search200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## searchWithHttpInfo

> ApiResponse<Search200Response> search searchWithHttpInfo(searchRequest, idempotencyKey)

Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        SearchRequest searchRequest = new SearchRequest(); // SearchRequest | 
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Search200Response> response = apiInstance.searchWithHttpInfo(searchRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#search");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **searchRequest** | [**SearchRequest**](SearchRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Search200Response**](Search200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## usage

> Usage200Response usage()

Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        try {
            Usage200Response result = apiInstance.usage();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#usage");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Usage200Response**](Usage200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## usageWithHttpInfo

> ApiResponse<Usage200Response> usage usageWithHttpInfo()

Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        try {
            ApiResponse<Usage200Response> response = apiInstance.usageWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#usage");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

ApiResponse<[**Usage200Response**](Usage200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |


## webhookStatus

> WebhookStatus200Response webhookStatus(id)

Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        try {
            WebhookStatus200Response result = apiInstance.webhookStatus(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#webhookStatus");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

## webhookStatusWithHttpInfo

> ApiResponse<WebhookStatus200Response> webhookStatus webhookStatusWithHttpInfo(id)

Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Example

```java
// Import classes:
import io.farlook.ApiClient;
import io.farlook.ApiException;
import io.farlook.ApiResponse;
import io.farlook.Configuration;
import io.farlook.auth.*;
import io.farlook.models.*;
import io.farlook.api.FarlookApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://farlook.invalid");
        
        // Configure HTTP bearer authorization: bearerAuth
        HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
        bearerAuth.setBearerToken("BEARER TOKEN");

        FarlookApi apiInstance = new FarlookApi(defaultClient);
        String id = "id_example"; // String | Job ID returned by map, crawl, batch extract or research.
        try {
            ApiResponse<WebhookStatus200Response> response = apiInstance.webhookStatusWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#webhookStatus");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

ApiResponse<[**WebhookStatus200Response**](WebhookStatus200Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

