
# Get Agents

Responds with a list of all agents.

> [!WARNING]
> Sample Information - WIP

## URL

```GET https://instance-url.com/v1/general/agents```

## Authorization

No access token required.

[access-token]: access-token

## Request Query Parameters

None.

## Example Request

GET https://instance-url.com/v1/general/agents

## Response Body

|Field|Type|Description|
|-----|----|-----------|
|AgentID|string|Unique identifier for the agent|
|ID|string|Database record ID|
|HostID|string|Associated host ID|
|Status|string|Agent status|
|...|...|...|

## Example Response
```json
[
  {
    "AgentID": "agent123",
    "ID": "agents:1",
    "HostID": "host123",
    "Status": "Active"
  },
  {
    "AgentID": "agent456",
    "ID": "agents:2",
    "HostID": "host456",
    "Status": "Inactive"
  }
]
```
## Response Codes

|Code|Description|
|----|-----------|
|200|OK - Successful retrieval|
|500|Internal Server Error - Failed to fetch agents or unmarshal data|

