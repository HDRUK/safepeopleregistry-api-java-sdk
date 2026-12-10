

# CustodianDeclarationVersion


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** | An immutable version of a Custodian&#39;s User declaration. |  [optional] |
|**version** | **Integer** |  |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) |  |  [optional] |
|**body** | **String** |  |  [optional] |
|**_file** | [**CustodianDeclarationVersionFile**](CustodianDeclarationVersionFile.md) |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| EMBEDDED | &quot;embedded&quot; |
| PDF | &quot;pdf&quot; |



