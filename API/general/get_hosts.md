# Get Hosts

Responds with a list of all hosts.

> [!WARNING]
> Sample Information - WIP

## URL

```GET https://instance-url.com/v1/general/hosts```

## Authorization

No access token required.

[access-token]: access-token

## Request Query Parameters

None.

## Example Request

GET https://instance-url.com/v1/general/hosts

## Response Body

|Field|Type|Description|
|-----|----|-----------|
|HostID|string|Unique identifier for the host|
|ID|string|Database record ID|
|Hostname|string|Name of the host|
|Location|string|Location of the host|
|...|...|...|

## Example Response
```json
[
  {
    "HostID": "host123",
    "ID": "hosts:1",
    "Hostname": "server01",
    "Location": "Data Center A"
  },
  {
    "HostID": "host456",
    "ID": "hosts:2",
    "Hostname": "server02",
    "Location": "Data Center B"
  }
]
```
## Response Codes

|Code|Description|
|----|-----------|
|200|OK - Successful retrieval|
|500|Internal Server Error - Failed to fetch hosts or unmarshal data|
