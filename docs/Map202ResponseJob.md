

# Map202ResponseJob


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**creditsReserved** | **Integer** |  |  |
|**creditsCharged** | **Integer** |  |  |
|**createdAt** | **OffsetDateTime** |  |  |
|**updatedAt** | **OffsetDateTime** |  |  |
|**result** | **Map&lt;String, Object&gt;** | Present after success. The result shape depends on job type. |  [optional] |
|**error** | **String** | Present when the job has an error. |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| MAP | &quot;map&quot; |
| CRAWL | &quot;crawl&quot; |
| RESEARCH | &quot;research&quot; |
| BATCH_EXTRACT | &quot;batch_extract&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| RUNNING | &quot;running&quot; |
| SUCCEEDED | &quot;succeeded&quot; |
| FAILED | &quot;failed&quot; |
| CANCELLED | &quot;cancelled&quot; |



