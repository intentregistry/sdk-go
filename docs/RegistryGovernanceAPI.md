# \RegistryGovernanceAPI

All URIs are relative to *http://localhost:3001*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V1PackagesScopeNameTagsGet**](RegistryGovernanceAPI.md#V1PackagesScopeNameTagsGet) | **Get** /v1/packages/{scope}/{name}/tags | List dist-tags for a package
[**V1PackagesScopeNameTagsTagPut**](RegistryGovernanceAPI.md#V1PackagesScopeNameTagsTagPut) | **Put** /v1/packages/{scope}/{name}/tags/{tag} | Set dist-tag target version (admin)
[**V1PackagesScopeNameVersionsVersionDeprecatePut**](RegistryGovernanceAPI.md#V1PackagesScopeNameVersionsVersionDeprecatePut) | **Put** /v1/packages/{scope}/{name}/versions/{version}/deprecate | Deprecate or clear deprecation for a version
[**V1PackagesScopeNameVersionsVersionQuarantinePut**](RegistryGovernanceAPI.md#V1PackagesScopeNameVersionsVersionQuarantinePut) | **Put** /v1/packages/{scope}/{name}/versions/{version}/quarantine | Quarantine a version (admin)
[**V1PackagesScopeNameVersionsVersionUnquarantinePut**](RegistryGovernanceAPI.md#V1PackagesScopeNameVersionsVersionUnquarantinePut) | **Put** /v1/packages/{scope}/{name}/versions/{version}/unquarantine | Remove quarantine from a version (admin)



## V1PackagesScopeNameTagsGet

> V1PackagesScopeNameTagsGet(ctx, scope, name).Execute()

List dist-tags for a package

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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.RegistryGovernanceAPI.V1PackagesScopeNameTagsGet(context.Background(), scope, name).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RegistryGovernanceAPI.V1PackagesScopeNameTagsGet``: %v\n", err)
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

### Other Parameters

Other parameters are passed through a pointer to a apiV1PackagesScopeNameTagsGetRequest struct via the builder pattern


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


## V1PackagesScopeNameTagsTagPut

> V1PackagesScopeNameTagsTagPut(ctx, scope, name, tag).Execute()

Set dist-tag target version (admin)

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
	tag := "tag_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.RegistryGovernanceAPI.V1PackagesScopeNameTagsTagPut(context.Background(), scope, name, tag).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RegistryGovernanceAPI.V1PackagesScopeNameTagsTagPut``: %v\n", err)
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
**tag** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiV1PackagesScopeNameTagsTagPutRequest struct via the builder pattern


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


## V1PackagesScopeNameVersionsVersionDeprecatePut

> V1PackagesScopeNameVersionsVersionDeprecatePut(ctx, scope, name, version).Execute()

Deprecate or clear deprecation for a version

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
	r, err := apiClient.RegistryGovernanceAPI.V1PackagesScopeNameVersionsVersionDeprecatePut(context.Background(), scope, name, version).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RegistryGovernanceAPI.V1PackagesScopeNameVersionsVersionDeprecatePut``: %v\n", err)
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

Other parameters are passed through a pointer to a apiV1PackagesScopeNameVersionsVersionDeprecatePutRequest struct via the builder pattern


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


## V1PackagesScopeNameVersionsVersionQuarantinePut

> V1PackagesScopeNameVersionsVersionQuarantinePut(ctx, scope, name, version).Execute()

Quarantine a version (admin)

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
	r, err := apiClient.RegistryGovernanceAPI.V1PackagesScopeNameVersionsVersionQuarantinePut(context.Background(), scope, name, version).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RegistryGovernanceAPI.V1PackagesScopeNameVersionsVersionQuarantinePut``: %v\n", err)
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

Other parameters are passed through a pointer to a apiV1PackagesScopeNameVersionsVersionQuarantinePutRequest struct via the builder pattern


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


## V1PackagesScopeNameVersionsVersionUnquarantinePut

> V1PackagesScopeNameVersionsVersionUnquarantinePut(ctx, scope, name, version).Execute()

Remove quarantine from a version (admin)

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
	r, err := apiClient.RegistryGovernanceAPI.V1PackagesScopeNameVersionsVersionUnquarantinePut(context.Background(), scope, name, version).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RegistryGovernanceAPI.V1PackagesScopeNameVersionsVersionUnquarantinePut``: %v\n", err)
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

Other parameters are passed through a pointer to a apiV1PackagesScopeNameVersionsVersionUnquarantinePutRequest struct via the builder pattern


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

