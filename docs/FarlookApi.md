# FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**authStatus**](FarlookApi.md#authStatus) | **GET** /v1/auth/status | Check your API key |
| [**authStatusWithHttpInfo**](FarlookApi.md#authStatusWithHttpInfo) | **GET** /v1/auth/status | Check your API key |
| [**batchExtract**](FarlookApi.md#batchExtract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**batchExtractWithHttpInfo**](FarlookApi.md#batchExtractWithHttpInfo) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**cancelJob**](FarlookApi.md#cancelJob) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**cancelJobWithHttpInfo**](FarlookApi.md#cancelJobWithHttpInfo) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**contents**](FarlookApi.md#contents) | **POST** /v1/contents | Read archived pages |
| [**contentsWithHttpInfo**](FarlookApi.md#contentsWithHttpInfo) | **POST** /v1/contents | Read archived pages |
| [**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**crawlWithHttpInfo**](FarlookApi.md#crawlWithHttpInfo) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**createMonitor**](FarlookApi.md#createMonitor) | **POST** /v1/monitors | Schedule page or site checks |
| [**createMonitorWithHttpInfo**](FarlookApi.md#createMonitorWithHttpInfo) | **POST** /v1/monitors | Schedule page or site checks |
| [**dataCall**](FarlookApi.md#dataCall) | **POST** /v1/data/{platform}/{method} | Call a Farlook Data method |
| [**dataCallWithHttpInfo**](FarlookApi.md#dataCallWithHttpInfo) | **POST** /v1/data/{platform}/{method} | Call a Farlook Data method |
| [**dataCategories**](FarlookApi.md#dataCategories) | **GET** /v1/data/categories | Read Data categories |
| [**dataCategoriesWithHttpInfo**](FarlookApi.md#dataCategoriesWithHttpInfo) | **GET** /v1/data/categories | Read Data categories |
| [**dataMethod**](FarlookApi.md#dataMethod) | **GET** /v1/data/methods/{platform}/{method} | Read Data method |
| [**dataMethodWithHttpInfo**](FarlookApi.md#dataMethodWithHttpInfo) | **GET** /v1/data/methods/{platform}/{method} | Read Data method |
| [**dataMethods**](FarlookApi.md#dataMethods) | **GET** /v1/data/methods | Read Data methods |
| [**dataMethodsWithHttpInfo**](FarlookApi.md#dataMethodsWithHttpInfo) | **GET** /v1/data/methods | Read Data methods |
| [**dataPlatform**](FarlookApi.md#dataPlatform) | **GET** /v1/data/platforms/{platform} | Read Data platform |
| [**dataPlatformWithHttpInfo**](FarlookApi.md#dataPlatformWithHttpInfo) | **GET** /v1/data/platforms/{platform} | Read Data platform |
| [**dataPlatforms**](FarlookApi.md#dataPlatforms) | **GET** /v1/data/platforms | Read Data platforms |
| [**dataPlatformsWithHttpInfo**](FarlookApi.md#dataPlatformsWithHttpInfo) | **GET** /v1/data/platforms | Read Data platforms |
| [**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**extractWithHttpInfo**](FarlookApi.md#extractWithHttpInfo) | **POST** /v1/extract | Turn a page into readable content |
| [**getMonitor**](FarlookApi.md#getMonitor) | **GET** /v1/monitors/{id} | Inspect a monitor and its pages |
| [**getMonitorWithHttpInfo**](FarlookApi.md#getMonitorWithHttpInfo) | **GET** /v1/monitors/{id} | Inspect a monitor and its pages |
| [**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobWithHttpInfo**](FarlookApi.md#jobWithHttpInfo) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**jobsWithHttpInfo**](FarlookApi.md#jobsWithHttpInfo) | **GET** /v1/jobs | List background jobs |
| [**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**logsWithHttpInfo**](FarlookApi.md#logsWithHttpInfo) | **GET** /v1/logs | List request logs |
| [**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**mapWithHttpInfo**](FarlookApi.md#mapWithHttpInfo) | **POST** /v1/map | Discover page and sitemap URLs |
| [**monitorHistory**](FarlookApi.md#monitorHistory) | **GET** /v1/monitors/{id}/history | Read change history and alert status |
| [**monitorHistoryWithHttpInfo**](FarlookApi.md#monitorHistoryWithHttpInfo) | **GET** /v1/monitors/{id}/history | Read change history and alert status |
| [**monitors**](FarlookApi.md#monitors) | **GET** /v1/monitors | List workspace monitors |
| [**monitorsWithHttpInfo**](FarlookApi.md#monitorsWithHttpInfo) | **GET** /v1/monitors | List workspace monitors |
| [**registerWebhook**](FarlookApi.md#registerWebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**registerWebhookWithHttpInfo**](FarlookApi.md#registerWebhookWithHttpInfo) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**researchWithHttpInfo**](FarlookApi.md#researchWithHttpInfo) | **POST** /v1/research | Generate a source-linked report |
| [**rewind**](FarlookApi.md#rewind) | **POST** /v1/rewind | Inspect page history |
| [**rewindWithHttpInfo**](FarlookApi.md#rewindWithHttpInfo) | **POST** /v1/rewind | Inspect page history |
| [**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**searchWithHttpInfo**](FarlookApi.md#searchWithHttpInfo) | **POST** /v1/search | Find pages across the web |
| [**stopMonitor**](FarlookApi.md#stopMonitor) | **DELETE** /v1/monitors/{id} | Stop a monitor and delete its history |
| [**stopMonitorWithHttpInfo**](FarlookApi.md#stopMonitorWithHttpInfo) | **DELETE** /v1/monitors/{id} | Stop a monitor and delete its history |
| [**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**usageWithHttpInfo**](FarlookApi.md#usageWithHttpInfo) | **GET** /v1/usage | Read your workspace balance |
| [**webhookStatus**](FarlookApi.md#webhookStatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |
| [**webhookStatusWithHttpInfo**](FarlookApi.md#webhookStatusWithHttpInfo) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |



## authStatus

> AuthStatus200Response authStatus()

Check your API key

Verify an active workspace API key and list its permissions. Credits are null without the usage scope.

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
            AuthStatus200Response result = apiInstance.authStatus();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#authStatus");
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

[**AuthStatus200Response**](AuthStatus200Response.md)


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

## authStatusWithHttpInfo

> ApiResponse<AuthStatus200Response> authStatus authStatusWithHttpInfo()

Check your API key

Verify an active workspace API key and list its permissions. Credits are null without the usage scope.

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
            ApiResponse<AuthStatus200Response> response = apiInstance.authStatusWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#authStatus");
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

ApiResponse<[**AuthStatus200Response**](AuthStatus200Response.md)>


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


## contents

> Contents200Response contents(contentsRequest, idempotencyKey)

Read archived pages

Read up to ten known URLs by a UTC cutoff. Normalized duplicates count once. Check statuses for missing pages. Never contacts the live site. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
        ContentsRequest contentsRequest = new ContentsRequest(); // ContentsRequest |
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Contents200Response result = apiInstance.contents(contentsRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#contents");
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
| **contentsRequest** | [**ContentsRequest**](ContentsRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Contents200Response**](Contents200Response.md)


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

## contentsWithHttpInfo

> ApiResponse<Contents200Response> contents contentsWithHttpInfo(contentsRequest, idempotencyKey)

Read archived pages

Read up to ten known URLs by a UTC cutoff. Normalized duplicates count once. Check statuses for missing pages. Never contacts the live site. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
        ContentsRequest contentsRequest = new ContentsRequest(); // ContentsRequest |
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Contents200Response> response = apiInstance.contentsWithHttpInfo(contentsRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#contents");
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
| **contentsRequest** | [**ContentsRequest**](ContentsRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Contents200Response**](Contents200Response.md)>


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


## createMonitor

> CreateMonitor201Response createMonitor(createMonitorRequest)

Schedule page or site checks

Create up to 10 schedules per workspace. Identical settings return the existing monitor. Failed checks are free.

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
        CreateMonitorRequest createMonitorRequest = new CreateMonitorRequest(); // CreateMonitorRequest |
        try {
            CreateMonitor201Response result = apiInstance.createMonitor(createMonitorRequest);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#createMonitor");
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
| **createMonitorRequest** | [**CreateMonitorRequest**](CreateMonitorRequest.md)|  | |

### Return type

[**CreateMonitor201Response**](CreateMonitor201Response.md)


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | New schedule created |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Different settings for this URL or workspace limit reached. |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |
| **200** | Existing schedule |  -  |

## createMonitorWithHttpInfo

> ApiResponse<CreateMonitor201Response> createMonitor createMonitorWithHttpInfo(createMonitorRequest)

Schedule page or site checks

Create up to 10 schedules per workspace. Identical settings return the existing monitor. Failed checks are free.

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
        CreateMonitorRequest createMonitorRequest = new CreateMonitorRequest(); // CreateMonitorRequest |
        try {
            ApiResponse<CreateMonitor201Response> response = apiInstance.createMonitorWithHttpInfo(createMonitorRequest);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#createMonitor");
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
| **createMonitorRequest** | [**CreateMonitorRequest**](CreateMonitorRequest.md)|  | |

### Return type

ApiResponse<[**CreateMonitor201Response**](CreateMonitor201Response.md)>


### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | New schedule created |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Different settings for this URL or workspace limit reached. |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |
| **200** | Existing schedule |  -  |


## dataCall

> Map<String, Object> dataCall(platform, method, requestBody, idempotencyKey)

Call a Farlook Data method

Check the scope and availability in GET /v1/data/methods/{platform}/{method}. Only methods marked Available accept live requests. Start allows 50 successful Social requests per workspace per UTC month, including pages. Reuse cursors with the same input. Replays outside the permitted retention period return 409.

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
        String platform = "platform_example"; // String | Platform identifier, e.g. twitter.
        String method = "method_example"; // String | Method identifier, e.g. profile.
        Map<String, Object> requestBody = {"username":"example"}; // Map<String, Object> |
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Map<String, Object> result = apiInstance.dataCall(platform, method, requestBody, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataCall");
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
| **platform** | **String**| Platform identifier, e.g. twitter. | |
| **method** | **String**| Method identifier, e.g. profile. | |
| **requestBody** | [**Map&lt;String, Object&gt;**](Object.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

**Map&lt;String, Object&gt;**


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

## dataCallWithHttpInfo

> ApiResponse<Map<String, Object>> dataCall dataCallWithHttpInfo(platform, method, requestBody, idempotencyKey)

Call a Farlook Data method

Check the scope and availability in GET /v1/data/methods/{platform}/{method}. Only methods marked Available accept live requests. Start allows 50 successful Social requests per workspace per UTC month, including pages. Reuse cursors with the same input. Replays outside the permitted retention period return 409.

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
        String platform = "platform_example"; // String | Platform identifier, e.g. twitter.
        String method = "method_example"; // String | Method identifier, e.g. profile.
        Map<String, Object> requestBody = {"username":"example"}; // Map<String, Object> |
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Map<String, Object>> response = apiInstance.dataCallWithHttpInfo(platform, method, requestBody, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataCall");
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
| **platform** | **String**| Platform identifier, e.g. twitter. | |
| **method** | **String**| Method identifier, e.g. profile. | |
| **requestBody** | [**Map&lt;String, Object&gt;**](Object.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<**Map&lt;String, Object&gt;**>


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


## dataCategories

> Map<String, Object> dataCategories(category, platform, q, limit, cursor)

Read Data categories

List the categories visible to this key. Filter by category, platform or search text.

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
        String category = "category_example"; // String | Catalog category.
        String platform = "platform_example"; // String | Catalog platform.
        String q = "q_example"; // String | Catalog q.
        Integer limit = 56; // Integer | Catalog limit.
        String cursor = "cursor_example"; // String | Catalog cursor.
        try {
            Map<String, Object> result = apiInstance.dataCategories(category, platform, q, limit, cursor);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataCategories");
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
| **category** | **String**| Catalog category. | [optional] |
| **platform** | **String**| Catalog platform. | [optional] |
| **q** | **String**| Catalog q. | [optional] |
| **limit** | **Integer**| Catalog limit. | [optional] |
| **cursor** | **String**| Catalog cursor. | [optional] |

### Return type

**Map&lt;String, Object&gt;**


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

## dataCategoriesWithHttpInfo

> ApiResponse<Map<String, Object>> dataCategories dataCategoriesWithHttpInfo(category, platform, q, limit, cursor)

Read Data categories

List the categories visible to this key. Filter by category, platform or search text.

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
        String category = "category_example"; // String | Catalog category.
        String platform = "platform_example"; // String | Catalog platform.
        String q = "q_example"; // String | Catalog q.
        Integer limit = 56; // Integer | Catalog limit.
        String cursor = "cursor_example"; // String | Catalog cursor.
        try {
            ApiResponse<Map<String, Object>> response = apiInstance.dataCategoriesWithHttpInfo(category, platform, q, limit, cursor);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataCategories");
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
| **category** | **String**| Catalog category. | [optional] |
| **platform** | **String**| Catalog platform. | [optional] |
| **q** | **String**| Catalog q. | [optional] |
| **limit** | **Integer**| Catalog limit. | [optional] |
| **cursor** | **String**| Catalog cursor. | [optional] |

### Return type

ApiResponse<**Map&lt;String, Object&gt;**>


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


## dataMethod

> Map<String, Object> dataMethod(platform, method)

Read Data method

Inspect the input and output schemas, page price, limits and examples for one method.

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
        String platform = "platform_example"; // String | Platform identifier.
        String method = "method_example"; // String | Method identifier.
        try {
            Map<String, Object> result = apiInstance.dataMethod(platform, method);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataMethod");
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
| **platform** | **String**| Platform identifier. | |
| **method** | **String**| Method identifier. | |

### Return type

**Map&lt;String, Object&gt;**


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

## dataMethodWithHttpInfo

> ApiResponse<Map<String, Object>> dataMethod dataMethodWithHttpInfo(platform, method)

Read Data method

Inspect the input and output schemas, page price, limits and examples for one method.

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
        String platform = "platform_example"; // String | Platform identifier.
        String method = "method_example"; // String | Method identifier.
        try {
            ApiResponse<Map<String, Object>> response = apiInstance.dataMethodWithHttpInfo(platform, method);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataMethod");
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
| **platform** | **String**| Platform identifier. | |
| **method** | **String**| Method identifier. | |

### Return type

ApiResponse<**Map&lt;String, Object&gt;**>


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


## dataMethods

> Map<String, Object> dataMethods(category, platform, q, limit, cursor)

Read Data methods

Browse method IDs, prices and delivery status. Planned Social schemas may change before release and have no published price. Only verified entries are available.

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
        String category = "category_example"; // String | Catalog category.
        String platform = "platform_example"; // String | Catalog platform.
        String q = "q_example"; // String | Catalog q.
        Integer limit = 56; // Integer | Catalog limit.
        String cursor = "cursor_example"; // String | Catalog cursor.
        try {
            Map<String, Object> result = apiInstance.dataMethods(category, platform, q, limit, cursor);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataMethods");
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
| **category** | **String**| Catalog category. | [optional] |
| **platform** | **String**| Catalog platform. | [optional] |
| **q** | **String**| Catalog q. | [optional] |
| **limit** | **Integer**| Catalog limit. | [optional] |
| **cursor** | **String**| Catalog cursor. | [optional] |

### Return type

**Map&lt;String, Object&gt;**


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

## dataMethodsWithHttpInfo

> ApiResponse<Map<String, Object>> dataMethods dataMethodsWithHttpInfo(category, platform, q, limit, cursor)

Read Data methods

Browse method IDs, prices and delivery status. Planned Social schemas may change before release and have no published price. Only verified entries are available.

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
        String category = "category_example"; // String | Catalog category.
        String platform = "platform_example"; // String | Catalog platform.
        String q = "q_example"; // String | Catalog q.
        Integer limit = 56; // Integer | Catalog limit.
        String cursor = "cursor_example"; // String | Catalog cursor.
        try {
            ApiResponse<Map<String, Object>> response = apiInstance.dataMethodsWithHttpInfo(category, platform, q, limit, cursor);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataMethods");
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
| **category** | **String**| Catalog category. | [optional] |
| **platform** | **String**| Catalog platform. | [optional] |
| **q** | **String**| Catalog q. | [optional] |
| **limit** | **Integer**| Catalog limit. | [optional] |
| **cursor** | **String**| Catalog cursor. | [optional] |

### Return type

ApiResponse<**Map&lt;String, Object&gt;**>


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


## dataPlatform

> Map<String, Object> dataPlatform(platform)

Read Data platform

Look up a platform and its category identifiers. Use the platform filter to list its methods.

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
        String platform = "platform_example"; // String | Platform identifier.
        try {
            Map<String, Object> result = apiInstance.dataPlatform(platform);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataPlatform");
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
| **platform** | **String**| Platform identifier. | |

### Return type

**Map&lt;String, Object&gt;**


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

## dataPlatformWithHttpInfo

> ApiResponse<Map<String, Object>> dataPlatform dataPlatformWithHttpInfo(platform)

Read Data platform

Look up a platform and its category identifiers. Use the platform filter to list its methods.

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
        String platform = "platform_example"; // String | Platform identifier.
        try {
            ApiResponse<Map<String, Object>> response = apiInstance.dataPlatformWithHttpInfo(platform);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataPlatform");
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
| **platform** | **String**| Platform identifier. | |

### Return type

ApiResponse<**Map&lt;String, Object&gt;**>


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


## dataPlatforms

> Map<String, Object> dataPlatforms(category, platform, q, limit, cursor)

Read Data platforms

Find platforms by name or identifier.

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
        String category = "category_example"; // String | Catalog category.
        String platform = "platform_example"; // String | Catalog platform.
        String q = "q_example"; // String | Catalog q.
        Integer limit = 56; // Integer | Catalog limit.
        String cursor = "cursor_example"; // String | Catalog cursor.
        try {
            Map<String, Object> result = apiInstance.dataPlatforms(category, platform, q, limit, cursor);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataPlatforms");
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
| **category** | **String**| Catalog category. | [optional] |
| **platform** | **String**| Catalog platform. | [optional] |
| **q** | **String**| Catalog q. | [optional] |
| **limit** | **Integer**| Catalog limit. | [optional] |
| **cursor** | **String**| Catalog cursor. | [optional] |

### Return type

**Map&lt;String, Object&gt;**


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

## dataPlatformsWithHttpInfo

> ApiResponse<Map<String, Object>> dataPlatforms dataPlatformsWithHttpInfo(category, platform, q, limit, cursor)

Read Data platforms

Find platforms by name or identifier.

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
        String category = "category_example"; // String | Catalog category.
        String platform = "platform_example"; // String | Catalog platform.
        String q = "q_example"; // String | Catalog q.
        Integer limit = 56; // Integer | Catalog limit.
        String cursor = "cursor_example"; // String | Catalog cursor.
        try {
            ApiResponse<Map<String, Object>> response = apiInstance.dataPlatformsWithHttpInfo(category, platform, q, limit, cursor);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#dataPlatforms");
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
| **category** | **String**| Catalog category. | [optional] |
| **platform** | **String**| Catalog platform. | [optional] |
| **q** | **String**| Catalog q. | [optional] |
| **limit** | **Integer**| Catalog limit. | [optional] |
| **cursor** | **String**| Catalog cursor. | [optional] |

### Return type

ApiResponse<**Map&lt;String, Object&gt;**>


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


## extract

> Extract200Response extract(extractRequest, idempotencyKey)

Turn a page into readable content

Extracts a public page or supported document, including PDFs with a text layer. A configured renderer can retry dynamic pages. Optional schema requests structured JSON after extraction. Browser actions and OCR are unavailable. Set snapshotAsOf for archive-only extraction with optional summary and highlights. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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

Extracts a public page or supported document, including PDFs with a text layer. A configured renderer can retry dynamic pages. Optional schema requests structured JSON after extraction. Browser actions and OCR are unavailable. Set snapshotAsOf for archive-only extraction with optional summary and highlights. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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


## getMonitor

> GetMonitor200Response getMonitor(id)

Inspect a monitor and its pages

Read the latest status, alert channels and discovered page schedules for a workspace monitor.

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
        String id = "id_example"; // String | Monitor ID returned by creation or listing.
        try {
            GetMonitor200Response result = apiInstance.getMonitor(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#getMonitor");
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
| **id** | **String**| Monitor ID returned by creation or listing. | |

### Return type

[**GetMonitor200Response**](GetMonitor200Response.md)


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

## getMonitorWithHttpInfo

> ApiResponse<GetMonitor200Response> getMonitor getMonitorWithHttpInfo(id)

Inspect a monitor and its pages

Read the latest status, alert channels and discovered page schedules for a workspace monitor.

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
        String id = "id_example"; // String | Monitor ID returned by creation or listing.
        try {
            ApiResponse<GetMonitor200Response> response = apiInstance.getMonitorWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#getMonitor");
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
| **id** | **String**| Monitor ID returned by creation or listing. | |

### Return type

ApiResponse<[**GetMonitor200Response**](GetMonitor200Response.md)>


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
| **operation** | **String**| Filter by billed operation. | [optional] [enum: search_basic, search_advanced, extract, map, crawl, research, batch_extract, website_to_markdown, ai_readiness, social, data, rewind, contents] |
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
| **operation** | **String**| Filter by billed operation. | [optional] [enum: search_basic, search_advanced, extract, map, crawl, research, batch_extract, website_to_markdown, ai_readiness, social, data, rewind, contents] |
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


## monitorHistory

> MonitorHistory200Response monitorHistory(id, before)

Read change history and alert status

Read up to 50 changes per page from the last 365 days, newest first. Use next_before for older changes.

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
        String id = "id_example"; // String | Monitor ID returned by creation or listing.
        Integer before = 56; // Integer | Exclusive cursor from next_before.
        try {
            MonitorHistory200Response result = apiInstance.monitorHistory(id, before);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#monitorHistory");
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
| **id** | **String**| Monitor ID returned by creation or listing. | |
| **before** | **Integer**| Exclusive cursor from next_before. | [optional] |

### Return type

[**MonitorHistory200Response**](MonitorHistory200Response.md)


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

## monitorHistoryWithHttpInfo

> ApiResponse<MonitorHistory200Response> monitorHistory monitorHistoryWithHttpInfo(id, before)

Read change history and alert status

Read up to 50 changes per page from the last 365 days, newest first. Use next_before for older changes.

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
        String id = "id_example"; // String | Monitor ID returned by creation or listing.
        Integer before = 56; // Integer | Exclusive cursor from next_before.
        try {
            ApiResponse<MonitorHistory200Response> response = apiInstance.monitorHistoryWithHttpInfo(id, before);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#monitorHistory");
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
| **id** | **String**| Monitor ID returned by creation or listing. | |
| **before** | **Integer**| Exclusive cursor from next_before. | [optional] |

### Return type

ApiResponse<[**MonitorHistory200Response**](MonitorHistory200Response.md)>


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


## monitors

> Monitors200Response monitors()

List workspace monitors

Read schedules and their latest check status, ordered by URL.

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
            Monitors200Response result = apiInstance.monitors();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#monitors");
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

[**Monitors200Response**](Monitors200Response.md)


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

## monitorsWithHttpInfo

> ApiResponse<Monitors200Response> monitors monitorsWithHttpInfo()

List workspace monitors

Read schedules and their latest check status, ordered by URL.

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
            ApiResponse<Monitors200Response> response = apiInstance.monitorsWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#monitors");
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

ApiResponse<[**Monitors200Response**](Monitors200Response.md)>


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

Searches for up to 10 source URLs in either mode, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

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

Searches for up to 10 source URLs in either mode, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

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


## rewind

> Rewind200Response rewind(rewindRequest, idempotencyKey)

Inspect page history

Read one archived URL with snapshotAsOf. For diff add compareAsOf and formats [\&quot;diff\&quot;]. For recent capture dates use formats [\&quot;timeline\&quot;] alone. Coverage is limited to the three latest eligible collections per cutoff. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
        RewindRequest rewindRequest = new RewindRequest(); // RewindRequest |
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            Rewind200Response result = apiInstance.rewind(rewindRequest, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#rewind");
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
| **rewindRequest** | [**RewindRequest**](RewindRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Rewind200Response**](Rewind200Response.md)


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

## rewindWithHttpInfo

> ApiResponse<Rewind200Response> rewind rewindWithHttpInfo(rewindRequest, idempotencyKey)

Inspect page history

Read one archived URL with snapshotAsOf. For diff add compareAsOf and formats [\&quot;diff\&quot;]. For recent capture dates use formats [\&quot;timeline\&quot;] alone. Coverage is limited to the three latest eligible collections per cutoff. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
        RewindRequest rewindRequest = new RewindRequest(); // RewindRequest |
        String idempotencyKey = "idempotencyKey_example"; // String | Use a unique key per logical operation and reuse it for retries with identical input.
        try {
            ApiResponse<Rewind200Response> response = apiInstance.rewindWithHttpInfo(rewindRequest, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#rewind");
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
| **rewindRequest** | [**RewindRequest**](RewindRequest.md)|  | |
| **idempotencyKey** | **String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

ApiResponse<[**Rewind200Response**](Rewind200Response.md)>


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


## search

> Search200Response search(searchRequest, idempotencyKey)

Find pages across the web

Returns up to 10 ranked search results and formatted excerpts. Basic and advanced use the same backend and price.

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

Returns up to 10 ranked search results and formatted excerpts. Basic and advanced use the same backend and price.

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


## stopMonitor

> StopMonitor200Response stopMonitor(id)

Stop a monitor and delete its history

Permanently delete the schedule, snapshots, history and pending notifications.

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
        String id = "id_example"; // String | Monitor ID returned by creation or listing.
        try {
            StopMonitor200Response result = apiInstance.stopMonitor(id);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#stopMonitor");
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
| **id** | **String**| Monitor ID returned by creation or listing. | |

### Return type

[**StopMonitor200Response**](StopMonitor200Response.md)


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

## stopMonitorWithHttpInfo

> ApiResponse<StopMonitor200Response> stopMonitor stopMonitorWithHttpInfo(id)

Stop a monitor and delete its history

Permanently delete the schedule, snapshots, history and pending notifications.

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
        String id = "id_example"; // String | Monitor ID returned by creation or listing.
        try {
            ApiResponse<StopMonitor200Response> response = apiInstance.stopMonitorWithHttpInfo(id);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling FarlookApi#stopMonitor");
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
| **id** | **String**| Monitor ID returned by creation or listing. | |

### Return type

ApiResponse<[**StopMonitor200Response**](StopMonitor200Response.md)>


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
