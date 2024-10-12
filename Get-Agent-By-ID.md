# Get Agent by ID

Retrieves the details of an agent by its ID.

> [!WARNING]
> Sample Information - WIP

## URL

```GET https://instance-url.com/v1/agents/?AgentID=<id>```

## Authorization

No access token required.

[access-token]: access-token

## Request Query Parameters

|Parameter|Type|Required|Description|
|---------|----|--------|-----------|
|AgentID|string|Yes|Base64 URL-safe encoded agent ID|

## Example Request

GET https://instance-url.com/v1/agents/?AgentID=QWdlbnRJRA

## Response Body

|Field|Type|Description|
|-----|----|-----------|
|AgentID|string|The agent's unique identifier|
|ID|string|Database record ID|
|HostID|string|The associated host ID|
|...|...|...|

## Example Response

```json
{
  "AgentID": "123e4567-e89b-12d3-a456-426614174000",
  "ID": "agents:1",
  "HostID": "host123",
  "Status": "Active"
}
```
## Response Codes

|Code|Description|
|----|-----------|
|200|OK - Successful retrieval|
|404|Not Found - Agent not found|
|500|Internal Server Error - Server error|
