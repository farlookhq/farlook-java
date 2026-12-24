

# CreateMonitorRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **URI** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
|**intervalSeconds** | **Integer** |  |  [optional] |
|**maxPages** | **Integer** | Include the starting URL. Set above 1 to discover same-origin links. |  [optional] |
|**alerts** | [**CreateMonitorRequestAlerts**](CreateMonitorRequestAlerts.md) |  |  [optional] |
