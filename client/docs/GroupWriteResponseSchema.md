# GroupWriteResponseSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** | The group id | [optional] 
**Name** | **string** | The name of the group | 
**Description** | Pointer to **NullableString** | A custom description of the group | [optional] 
**MappingsSSO** | Pointer to **[]string** | A list of SSO groups that should map to this Unleash group | [optional] 
**RootRole** | Pointer to **NullableFloat32** | A role id that is used as the root role for all users in this group. This can be either the id of the Viewer, Editor or Admin role. | [optional] 
**CreatedBy** | Pointer to **NullableString** | A user who created this group | [optional] 
**CreatedAt** | Pointer to **NullableTime** | When was this group created | [optional] 
**Projects** | Pointer to **[]string** | A list of projects where this group is used | [optional] 
**UserCount** | Pointer to **int32** | The number of users that belong to this group | [optional] 
**ScimId** | Pointer to **NullableString** | The SCIM ID of the group, only present if managed by SCIM | [optional] 

## Methods

### NewGroupWriteResponseSchema

`func NewGroupWriteResponseSchema(name string, ) *GroupWriteResponseSchema`

NewGroupWriteResponseSchema instantiates a new GroupWriteResponseSchema object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGroupWriteResponseSchemaWithDefaults

`func NewGroupWriteResponseSchemaWithDefaults() *GroupWriteResponseSchema`

NewGroupWriteResponseSchemaWithDefaults instantiates a new GroupWriteResponseSchema object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GroupWriteResponseSchema) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GroupWriteResponseSchema) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GroupWriteResponseSchema) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GroupWriteResponseSchema) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *GroupWriteResponseSchema) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GroupWriteResponseSchema) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GroupWriteResponseSchema) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *GroupWriteResponseSchema) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GroupWriteResponseSchema) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GroupWriteResponseSchema) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GroupWriteResponseSchema) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *GroupWriteResponseSchema) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *GroupWriteResponseSchema) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetMappingsSSO

`func (o *GroupWriteResponseSchema) GetMappingsSSO() []string`

GetMappingsSSO returns the MappingsSSO field if non-nil, zero value otherwise.

### GetMappingsSSOOk

`func (o *GroupWriteResponseSchema) GetMappingsSSOOk() (*[]string, bool)`

GetMappingsSSOOk returns a tuple with the MappingsSSO field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMappingsSSO

`func (o *GroupWriteResponseSchema) SetMappingsSSO(v []string)`

SetMappingsSSO sets MappingsSSO field to given value.

### HasMappingsSSO

`func (o *GroupWriteResponseSchema) HasMappingsSSO() bool`

HasMappingsSSO returns a boolean if a field has been set.

### GetRootRole

`func (o *GroupWriteResponseSchema) GetRootRole() float32`

GetRootRole returns the RootRole field if non-nil, zero value otherwise.

### GetRootRoleOk

`func (o *GroupWriteResponseSchema) GetRootRoleOk() (*float32, bool)`

GetRootRoleOk returns a tuple with the RootRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootRole

`func (o *GroupWriteResponseSchema) SetRootRole(v float32)`

SetRootRole sets RootRole field to given value.

### HasRootRole

`func (o *GroupWriteResponseSchema) HasRootRole() bool`

HasRootRole returns a boolean if a field has been set.

### SetRootRoleNil

`func (o *GroupWriteResponseSchema) SetRootRoleNil(b bool)`

 SetRootRoleNil sets the value for RootRole to be an explicit nil

### UnsetRootRole
`func (o *GroupWriteResponseSchema) UnsetRootRole()`

UnsetRootRole ensures that no value is present for RootRole, not even an explicit nil
### GetCreatedBy

`func (o *GroupWriteResponseSchema) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *GroupWriteResponseSchema) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *GroupWriteResponseSchema) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.

### HasCreatedBy

`func (o *GroupWriteResponseSchema) HasCreatedBy() bool`

HasCreatedBy returns a boolean if a field has been set.

### SetCreatedByNil

`func (o *GroupWriteResponseSchema) SetCreatedByNil(b bool)`

 SetCreatedByNil sets the value for CreatedBy to be an explicit nil

### UnsetCreatedBy
`func (o *GroupWriteResponseSchema) UnsetCreatedBy()`

UnsetCreatedBy ensures that no value is present for CreatedBy, not even an explicit nil
### GetCreatedAt

`func (o *GroupWriteResponseSchema) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GroupWriteResponseSchema) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GroupWriteResponseSchema) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GroupWriteResponseSchema) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### SetCreatedAtNil

`func (o *GroupWriteResponseSchema) SetCreatedAtNil(b bool)`

 SetCreatedAtNil sets the value for CreatedAt to be an explicit nil

### UnsetCreatedAt
`func (o *GroupWriteResponseSchema) UnsetCreatedAt()`

UnsetCreatedAt ensures that no value is present for CreatedAt, not even an explicit nil
### GetProjects

`func (o *GroupWriteResponseSchema) GetProjects() []string`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *GroupWriteResponseSchema) GetProjectsOk() (*[]string, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *GroupWriteResponseSchema) SetProjects(v []string)`

SetProjects sets Projects field to given value.

### HasProjects

`func (o *GroupWriteResponseSchema) HasProjects() bool`

HasProjects returns a boolean if a field has been set.

### GetUserCount

`func (o *GroupWriteResponseSchema) GetUserCount() int32`

GetUserCount returns the UserCount field if non-nil, zero value otherwise.

### GetUserCountOk

`func (o *GroupWriteResponseSchema) GetUserCountOk() (*int32, bool)`

GetUserCountOk returns a tuple with the UserCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserCount

`func (o *GroupWriteResponseSchema) SetUserCount(v int32)`

SetUserCount sets UserCount field to given value.

### HasUserCount

`func (o *GroupWriteResponseSchema) HasUserCount() bool`

HasUserCount returns a boolean if a field has been set.

### GetScimId

`func (o *GroupWriteResponseSchema) GetScimId() string`

GetScimId returns the ScimId field if non-nil, zero value otherwise.

### GetScimIdOk

`func (o *GroupWriteResponseSchema) GetScimIdOk() (*string, bool)`

GetScimIdOk returns a tuple with the ScimId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScimId

`func (o *GroupWriteResponseSchema) SetScimId(v string)`

SetScimId sets ScimId field to given value.

### HasScimId

`func (o *GroupWriteResponseSchema) HasScimId() bool`

HasScimId returns a boolean if a field has been set.

### SetScimIdNil

`func (o *GroupWriteResponseSchema) SetScimIdNil(b bool)`

 SetScimIdNil sets the value for ScimId to be an explicit nil

### UnsetScimId
`func (o *GroupWriteResponseSchema) UnsetScimId()`

UnsetScimId ensures that no value is present for ScimId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


