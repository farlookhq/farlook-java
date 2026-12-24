

# Monitors200ResponseMonitorsInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**url** | **URI** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
|**intervalSeconds** | **Integer** |  |  |
|**maxPages** | **Integer** | Include the starting URL. Set above 1 to discover same-origin links. |  |
|**channels** | [**List&lt;ChannelsEnum&gt;**](#List&lt;ChannelsEnum&gt;) |  |  |
|**status** | **String** |  |  |
|**checkedAt** | **String** |  |  |
|**nextCheckAt** | **String** |  |  |
|**failures** | **Integer** |  |  |
|**lastChange** | **Object** |  |  |



## Enum: List&lt;ChannelsEnum&gt;

| Name | Value |
|---- | -----|
| EMAIL | &quot;email&quot; |
| SLACK | &quot;slack&quot; |
| WEBHOOK | &quot;webhook&quot; |
