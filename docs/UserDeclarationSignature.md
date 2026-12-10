

# UserDeclarationSignature


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** | A User&#39;s signature of one version of a Custodian&#39;s declaration.  Everything except the reminder timestamps is covered by the seal, and the model refuses to change sealed fields once written. |  [optional] |
|**custodianId** | **Integer** |  |  [optional] |
|**registryId** | **Integer** |  |  [optional] |
|**method** | [**MethodEnum**](#MethodEnum) |  |  [optional] |
|**signedName** | **String** |  |  [optional] |
|**signedAt** | **OffsetDateTime** |  |  [optional] |
|**expiresAt** | **OffsetDateTime** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**version** | [**CustodianDeclarationVersion**](CustodianDeclarationVersion.md) |  |  [optional] |
|**_file** | [**CustodianDeclarationVersionFile**](CustodianDeclarationVersionFile.md) |  |  [optional] |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| TYPED | &quot;typed&quot; |
| UPLOAD | &quot;upload&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SIGNED | &quot;signed&quot; |
| EXPIRED | &quot;expired&quot; |



