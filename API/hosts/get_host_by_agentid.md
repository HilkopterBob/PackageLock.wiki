
# Get Host by Agent ID

Finds the host associated with a given agent ID.

> [!WARNING]
> Sample Information - WIP

## URL

```GET https://instance-url.com/v1/agents/?AgentID=<id>/host```

## Authorization

No access token required.

[access-token]: access-token

## Request Query Parameters

|Parameter|Type|Required|Description|
|---------|----|--------|-----------|
|AgentID|string|Yes|Base64 URL-safe encoded agent ID|

## Example Request

GET https://instance-url.com/v1/agents/?AgentID=QWdlbnRJRA/host

## Response Body

|Field|Type|Description|
|-----|----|-----------|
|HostID|string|The host's unique identifier|
|ID|string|Database record ID|
|Hostname|string|Name of the host|
|...|...|...|

## Example Response
```json
{
  "HostID": "host123",
  "ID": "hosts:1",
  "Hostname": "server01",
  "Location": "Data Center A"
}
```
## Response Codes

|Code|Description|
|----|-----------|
|200|OK - Successful retrieval|
|404|Not Found - Host not found|
|500|Internal Server Error - Server error|
