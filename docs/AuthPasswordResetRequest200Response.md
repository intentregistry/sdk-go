# AuthPasswordResetRequest200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**ResetToken** | Pointer to **NullableString** |  | [optional] 
**ExpiresIn** | Pointer to **NullableInt32** |  | [optional] 

## Methods

### NewAuthPasswordResetRequest200Response

`func NewAuthPasswordResetRequest200Response() *AuthPasswordResetRequest200Response`

NewAuthPasswordResetRequest200Response instantiates a new AuthPasswordResetRequest200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuthPasswordResetRequest200ResponseWithDefaults

`func NewAuthPasswordResetRequest200ResponseWithDefaults() *AuthPasswordResetRequest200Response`

NewAuthPasswordResetRequest200ResponseWithDefaults instantiates a new AuthPasswordResetRequest200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *AuthPasswordResetRequest200Response) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *AuthPasswordResetRequest200Response) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *AuthPasswordResetRequest200Response) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *AuthPasswordResetRequest200Response) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetResetToken

`func (o *AuthPasswordResetRequest200Response) GetResetToken() string`

GetResetToken returns the ResetToken field if non-nil, zero value otherwise.

### GetResetTokenOk

`func (o *AuthPasswordResetRequest200Response) GetResetTokenOk() (*string, bool)`

GetResetTokenOk returns a tuple with the ResetToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResetToken

`func (o *AuthPasswordResetRequest200Response) SetResetToken(v string)`

SetResetToken sets ResetToken field to given value.

### HasResetToken

`func (o *AuthPasswordResetRequest200Response) HasResetToken() bool`

HasResetToken returns a boolean if a field has been set.

### SetResetTokenNil

`func (o *AuthPasswordResetRequest200Response) SetResetTokenNil(b bool)`

 SetResetTokenNil sets the value for ResetToken to be an explicit nil

### UnsetResetToken
`func (o *AuthPasswordResetRequest200Response) UnsetResetToken()`

UnsetResetToken ensures that no value is present for ResetToken, not even an explicit nil
### GetExpiresIn

`func (o *AuthPasswordResetRequest200Response) GetExpiresIn() int32`

GetExpiresIn returns the ExpiresIn field if non-nil, zero value otherwise.

### GetExpiresInOk

`func (o *AuthPasswordResetRequest200Response) GetExpiresInOk() (*int32, bool)`

GetExpiresInOk returns a tuple with the ExpiresIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresIn

`func (o *AuthPasswordResetRequest200Response) SetExpiresIn(v int32)`

SetExpiresIn sets ExpiresIn field to given value.

### HasExpiresIn

`func (o *AuthPasswordResetRequest200Response) HasExpiresIn() bool`

HasExpiresIn returns a boolean if a field has been set.

### SetExpiresInNil

`func (o *AuthPasswordResetRequest200Response) SetExpiresInNil(b bool)`

 SetExpiresInNil sets the value for ExpiresIn to be an explicit nil

### UnsetExpiresIn
`func (o *AuthPasswordResetRequest200Response) UnsetExpiresIn()`

UnsetExpiresIn ensures that no value is present for ExpiresIn, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


