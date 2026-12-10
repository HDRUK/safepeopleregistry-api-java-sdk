# DataAccessRequestApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**a1a2829c6796371c6818a152d9344c0f**](DataAccessRequestApi.md#a1a2829c6796371c6818a152d9344c0f) | **POST** /api/v1/projects/{id}/data_access_request | Open the researcher&#39;s data access requests for a project |
| [**b71e5dd2f76643e2f85afcba8d14afe0**](DataAccessRequestApi.md#b71e5dd2f76643e2f85afcba8d14afe0) | **POST** /api/v1/projects/{id}/data_access_request/applications | Start a new data access request for a project |
| [**call2680f14c838b5bd3d22b7dda5ad01d57**](DataAccessRequestApi.md#call2680f14c838b5bd3d22b7dda5ad01d57) | **POST** /api/v1/data_access_module/session | A fresh Data Access Module session token for the signed-in user |
| [**call28557622d0c510a23def7cae211851d2**](DataAccessRequestApi.md#call28557622d0c510a23def7cae211851d2) | **POST** /api/v1/data_access_module/custodian_settings | A one-time link to the Data Access Module&#39;s settings for a custodian admin |
| [**call4d6e8226561fe7294f259a77026c7787**](DataAccessRequestApi.md#call4d6e8226561fe7294f259a77026c7787) | **POST** /api/v1/data_access_module/custodian_session | A Data Access Module session token for a custodian user |


<a id="a1a2829c6796371c6818a152d9344c0f"></a>
# **a1a2829c6796371c6818a152d9344c0f**
> A1a2829c6796371c6818a152d9344c0f200Response a1a2829c6796371c6818a152d9344c0f(id)

Open the researcher&#39;s data access requests for a project

Only researchers on the project. Returns a short-lived DAM session token, the project&#39;s dataset ids (to list its applications in the DAM) and the applications still in progress. Nothing is created.

### Example
```java
// Import classes:
import uk.ac.hdruk.safepeopleregistryapi.ApiClient;
import uk.ac.hdruk.safepeopleregistryapi.ApiException;
import uk.ac.hdruk.safepeopleregistryapi.Configuration;
import uk.ac.hdruk.safepeopleregistryapi.models.*;
import uk.ac.hdruk.safepeopleregistryapi.api.DataAccessRequestApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");

    DataAccessRequestApi apiInstance = new DataAccessRequestApi(defaultClient);
    Integer id = 56; // Integer | 
    try {
      A1a2829c6796371c6818a152d9344c0f200Response result = apiInstance.a1a2829c6796371c6818a152d9344c0f(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DataAccessRequestApi#a1a2829c6796371c6818a152d9344c0f");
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
| **id** | **Integer**|  | |

### Return type

[**A1a2829c6796371c6818a152d9344c0f200Response**](A1a2829c6796371c6818a152d9344c0f200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | The project has no data custodians |  -  |
| **403** | Not a researcher on the project |  -  |
| **502** | The Data Access Module returned an error |  -  |
| **503** | The Data Access Module is not configured |  -  |

<a id="b71e5dd2f76643e2f85afcba8d14afe0"></a>
# **b71e5dd2f76643e2f85afcba8d14afe0**
> B71e5dd2f76643e2f85afcba8d14afe0201Response b71e5dd2f76643e2f85afcba8d14afe0(id)

Start a new data access request for a project

Only researchers on the project, and only when none of theirs for it is in progress (a draft, or being reviewed).

### Example
```java
// Import classes:
import uk.ac.hdruk.safepeopleregistryapi.ApiClient;
import uk.ac.hdruk.safepeopleregistryapi.ApiException;
import uk.ac.hdruk.safepeopleregistryapi.Configuration;
import uk.ac.hdruk.safepeopleregistryapi.models.*;
import uk.ac.hdruk.safepeopleregistryapi.api.DataAccessRequestApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");

    DataAccessRequestApi apiInstance = new DataAccessRequestApi(defaultClient);
    Integer id = 56; // Integer | 
    try {
      B71e5dd2f76643e2f85afcba8d14afe0201Response result = apiInstance.b71e5dd2f76643e2f85afcba8d14afe0(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DataAccessRequestApi#b71e5dd2f76643e2f85afcba8d14afe0");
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
| **id** | **Integer**|  | |

### Return type

[**B71e5dd2f76643e2f85afcba8d14afe0201Response**](B71e5dd2f76643e2f85afcba8d14afe0201Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | The project has no data custodians |  -  |
| **403** | Not a researcher on the project |  -  |
| **409** | A request for the project is already in progress |  -  |
| **502** | The Data Access Module returned an error |  -  |
| **503** | The Data Access Module is not configured |  -  |

<a id="call2680f14c838b5bd3d22b7dda5ad01d57"></a>
# **call2680f14c838b5bd3d22b7dda5ad01d57**
> Model2680f14c838b5bd3d22b7dda5ad01d57200Response call2680f14c838b5bd3d22b7dda5ad01d57()

A fresh Data Access Module session token for the signed-in user

### Example
```java
// Import classes:
import uk.ac.hdruk.safepeopleregistryapi.ApiClient;
import uk.ac.hdruk.safepeopleregistryapi.ApiException;
import uk.ac.hdruk.safepeopleregistryapi.Configuration;
import uk.ac.hdruk.safepeopleregistryapi.models.*;
import uk.ac.hdruk.safepeopleregistryapi.api.DataAccessRequestApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");

    DataAccessRequestApi apiInstance = new DataAccessRequestApi(defaultClient);
    try {
      Model2680f14c838b5bd3d22b7dda5ad01d57200Response result = apiInstance.call2680f14c838b5bd3d22b7dda5ad01d57();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DataAccessRequestApi#call2680f14c838b5bd3d22b7dda5ad01d57");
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

[**Model2680f14c838b5bd3d22b7dda5ad01d57200Response**](Model2680f14c838b5bd3d22b7dda5ad01d57200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **502** | The Data Access Module returned an error |  -  |
| **503** | The Data Access Module is not configured |  -  |

<a id="call28557622d0c510a23def7cae211851d2"></a>
# **call28557622d0c510a23def7cae211851d2**
> Model28557622d0c510a23def7cae211851d2200Response call28557622d0c510a23def7cae211851d2()

A one-time link to the Data Access Module&#39;s settings for a custodian admin

Signs the user in to the DAM web app at their custodian&#39;s application form templates. CUSTODIAN_ADMIN only.

### Example
```java
// Import classes:
import uk.ac.hdruk.safepeopleregistryapi.ApiClient;
import uk.ac.hdruk.safepeopleregistryapi.ApiException;
import uk.ac.hdruk.safepeopleregistryapi.Configuration;
import uk.ac.hdruk.safepeopleregistryapi.models.*;
import uk.ac.hdruk.safepeopleregistryapi.api.DataAccessRequestApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");

    DataAccessRequestApi apiInstance = new DataAccessRequestApi(defaultClient);
    try {
      Model28557622d0c510a23def7cae211851d2200Response result = apiInstance.call28557622d0c510a23def7cae211851d2();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DataAccessRequestApi#call28557622d0c510a23def7cae211851d2");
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

[**Model28557622d0c510a23def7cae211851d2200Response**](Model28557622d0c510a23def7cae211851d2200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **403** | Not a custodian admin |  -  |
| **502** | The Data Access Module returned an error |  -  |
| **503** | The Data Access Module is not configured |  -  |

<a id="call4d6e8226561fe7294f259a77026c7787"></a>
# **call4d6e8226561fe7294f259a77026c7787**
> Model4d6e8226561fe7294f259a77026c7787200Response call4d6e8226561fe7294f259a77026c7787()

A Data Access Module session token for a custodian user

For the embedded custodian screens. The DAM permissions follow the user&#39;s SPR permissions: every custodian user reviews; CUSTODIAN_APPROVER also decides and assigns reviewers; CUSTODIAN_ADMIN also sets up the custodian&#39;s form and notifications (settings: true).

### Example
```java
// Import classes:
import uk.ac.hdruk.safepeopleregistryapi.ApiClient;
import uk.ac.hdruk.safepeopleregistryapi.ApiException;
import uk.ac.hdruk.safepeopleregistryapi.Configuration;
import uk.ac.hdruk.safepeopleregistryapi.models.*;
import uk.ac.hdruk.safepeopleregistryapi.api.DataAccessRequestApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");

    DataAccessRequestApi apiInstance = new DataAccessRequestApi(defaultClient);
    try {
      Model4d6e8226561fe7294f259a77026c7787200Response result = apiInstance.call4d6e8226561fe7294f259a77026c7787();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DataAccessRequestApi#call4d6e8226561fe7294f259a77026c7787");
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

[**Model4d6e8226561fe7294f259a77026c7787200Response**](Model4d6e8226561fe7294f259a77026c7787200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **403** | Not a custodian user |  -  |
| **502** | The Data Access Module returned an error |  -  |
| **503** | The Data Access Module is not configured |  -  |

