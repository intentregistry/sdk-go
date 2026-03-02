# AuthPasswordResetConfirmRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Token** | **string** |  | 
**NewPassword** | **string** |  | 

## Methods

### NewAuthPasswordResetConfirmRequest

`func NewAuthPasswordResetConfirmRequest(token string, newPassword string, ) *AuthPasswordResetConfirmRequest`

NewAuthPasswordResetConfirmRequest instantiates a new AuthPasswordResetConfirmRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuthPasswordResetConfirmRequestWithDefaults

`func NewAuthPasswordResetConfirmRequestWithDefaults() *AuthPasswordResetConfirmRequest`

NewAuthPasswordResetConfirmRequestWithDefaults instantiates a new AuthPasswordResetConfirmRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetToken

`func (o *AuthPasswordResetConfirmRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *AuthPasswordResetConfirmRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *AuthPasswordResetConfirmRequest) SetToken(v string)`

SetToken sets Token field to given value.


### GetNewPassword

`func (o *AuthPasswordResetConfirmRequest) GetNewPassword() string`

GetNewPassword returns the NewPassword field if non-nil, zero value otherwise.

### GetNewPasswordOk

`func (o *AuthPasswordResetConfirmRequest) GetNewPasswordOk() (*string, bool)`

GetNewPasswordOk returns a tuple with the NewPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewPassword

`func (o *AuthPasswordResetConfirmRequest) SetNewPassword(v string)`

SetNewPassword sets NewPassword field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


