# \TrustedPublishingAPI

All URIs are relative to *http://localhost:3001*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V1PackagesScopeNameVersionsVersionProvenanceGet**](TrustedPublishingAPI.md#V1PackagesScopeNameVersionsVersionProvenanceGet) | **Get** /v1/packages/{scope}/{name}/versions/{version}/provenance | Get provenance for a package version
[**V1PackagesScopeNameVersionsVersionProvenancePut**](TrustedPublishingAPI.md#V1PackagesScopeNameVersionsVersionProvenancePut) | **Put** /v1/packages/{scope}/{name}/versions/{version}/provenance | Upsert provenance for a package version
[**V1PublishOidcExchangePost**](TrustedPublishingAPI.md#V1PublishOidcExchangePost) | **Post** /v1/publish/oidc/exchange | Exchange trusted OIDC identity for short-lived publish token



## V1PackagesScopeNameVersionsVersionProvenanceGet

> V1PackagesScopeNameVersionsVersionProvenanceGet(ctx, scope, name, version).Execute()

Get provenance for a package version

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	scope := "scope_example" // string | 
	name := "name_example" // string | 
	version := "version_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.TrustedPublishingAPI.V1PackagesScopeNameVersionsVersionProvenanceGet(context.Background(), scope, name, version).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrustedPublishingAPI.V1PackagesScopeNameVersionsVersionProvenanceGet``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**scope** | **string** |  | 
**name** | **string** |  | 
**version** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1PackagesScopeNameVersionsVersionProvenanceGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1PackagesScopeNameVersionsVersionProvenancePut

> V1PackagesScopeNameVersionsVersionProvenancePut(ctx, scope, name, version).Execute()

Upsert provenance for a package version

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	scope := "scope_example" // string | 
	name := "name_example" // string | 
	version := "version_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.TrustedPublishingAPI.V1PackagesScopeNameVersionsVersionProvenancePut(context.Background(), scope, name, version).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrustedPublishingAPI.V1PackagesScopeNameVersionsVersionProvenancePut``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**scope** | **string** |  | 
**name** | **string** |  | 
**version** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1PackagesScopeNameVersionsVersionProvenancePutRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

 (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## V1PublishOidcExchangePost

> V1PublishOidcExchangePost(ctx).Execute()

Exchange trusted OIDC identity for short-lived publish token

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.TrustedPublishingAPI.V1PublishOidcExchangePost(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrustedPublishingAPI.V1PublishOidcExchangePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiV1PublishOidcExchangePostRequest struct via the builder pattern


### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

