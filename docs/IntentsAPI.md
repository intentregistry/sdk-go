# \IntentsAPI

All URIs are relative to *http://localhost:3001*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateIntent**](IntentsAPI.md#CreateIntent) | **Post** /v1/intents | Create a new intent
[**GetIntentById**](IntentsAPI.md#GetIntentById) | **Get** /v1/intents/{intentId} | Get intent by id
[**ListIntents**](IntentsAPI.md#ListIntents) | **Get** /v1/intents | List intents



## CreateIntent

> Intent CreateIntent(ctx).IntentCreateRequest(intentCreateRequest).Execute()

Create a new intent

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/intentregistry/sdk-go"
)

func main() {
	intentCreateRequest := *openapiclient.NewIntentCreateRequest("Key_example", "Title_example") // IntentCreateRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IntentsAPI.CreateIntent(context.Background()).IntentCreateRequest(intentCreateRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IntentsAPI.CreateIntent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateIntent`: Intent
	fmt.Fprintf(os.Stdout, "Response from `IntentsAPI.CreateIntent`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateIntentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **intentCreateRequest** | [**IntentCreateRequest**](IntentCreateRequest.md) |  | 

### Return type

[**Intent**](Intent.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetIntentById

> Intent GetIntentById(ctx, intentId).Execute()

Get intent by id

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/intentregistry/sdk-go"
)

func main() {
	intentId := "intentId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IntentsAPI.GetIntentById(context.Background(), intentId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IntentsAPI.GetIntentById``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIntentById`: Intent
	fmt.Fprintf(os.Stdout, "Response from `IntentsAPI.GetIntentById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**intentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetIntentByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Intent**](Intent.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListIntents

> IntentListResponse ListIntents(ctx).Limit(limit).Cursor(cursor).Execute()

List intents

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/intentregistry/sdk-go"
)

func main() {
	limit := int32(56) // int32 |  (optional) (default to 50)
	cursor := "cursor_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IntentsAPI.ListIntents(context.Background()).Limit(limit).Cursor(cursor).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IntentsAPI.ListIntents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListIntents`: IntentListResponse
	fmt.Fprintf(os.Stdout, "Response from `IntentsAPI.ListIntents`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListIntentsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int32** |  | [default to 50]
 **cursor** | **string** |  | 

### Return type

[**IntentListResponse**](IntentListResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

