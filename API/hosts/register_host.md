# Register Host

Registers a new host.

> [!WARNING]
> Sample Information - WIP

## URL

```POST https://instance-url.com/v1/hosts/register```

## Authorization

No access token required.

[access-token]: access-token

## Request Body Parameters

|Parameter|Type|Required|Description|
|---------|----|--------|-----------|
|HostID|string|Yes|Unique identifier for the host|
|Hostname|string|Yes|Name of the host|
|Location|string|No|Location of the host|
|...|...|...|...|

## Example Request
```json
{
  "HostID": "host123",
  "Hostname": "server01",
  "Location": "Data Center A"
}
```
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
|201|Created - Host successfully registered|
|400|Bad Request - Cannot parse JSON|
|500|Internal Server Error - Server error|

