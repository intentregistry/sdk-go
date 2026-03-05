# PackagesListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]PackageListItem**](PackageListItem.md) |  | 
**Pagination** | [**PackagesPagination**](PackagesPagination.md) |  | 

## Methods

### NewPackagesListResponse

`func NewPackagesListResponse(items []PackageListItem, pagination PackagesPagination, ) *PackagesListResponse`

NewPackagesListResponse instantiates a new PackagesListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPackagesListResponseWithDefaults

`func NewPackagesListResponseWithDefaults() *PackagesListResponse`

NewPackagesListResponseWithDefaults instantiates a new PackagesListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *PackagesListResponse) GetItems() []PackageListItem`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *PackagesListResponse) GetItemsOk() (*[]PackageListItem, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *PackagesListResponse) SetItems(v []PackageListItem)`

SetItems sets Items field to given value.


### GetPagination

`func (o *PackagesListResponse) GetPagination() PackagesPagination`

GetPagination returns the Pagination field if non-nil, zero value otherwise.

### GetPaginationOk

`func (o *PackagesListResponse) GetPaginationOk() (*PackagesPagination, bool)`

GetPaginationOk returns a tuple with the Pagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPagination

`func (o *PackagesListResponse) SetPagination(v PackagesPagination)`

SetPagination sets Pagination field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


