# Login

Authenticates a user and returns a JWT token upon successful login.

> [!WARNING]
> Sample Information - WIP

## URL

```POST https://instance-url.com/v1/auth/login```

## Authorization

No access token required.

[access-token]: access-token

## Request Body Parameters

|Parameter|Type|Required|Description|
|---------|----|--------|-----------|
|username|string|Yes|The user's username|
|password|string|Yes|The user's password|

## Example Request
```json
{
  "username": "john_doe",
  "password": "password123"
}
```

## Response Body

|Field|Type|Description|
|-----|----|-----------|
|KeyValue|string|The generated JWT token|
|Description|string|Description of the token|
|AccessSeperation|boolean|Indicates if access is separated|
|AccessRights|array of strings|List of access rights|
|CreationTime|string (timestamp)|Token creation time|
|UpdateTime|string (timestamp)|Token update time|

## Example Response

```json
{
  "KeyValue": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "Description": "User Generated JWT",
  "AccessSeperation": false,
  "AccessRights": [],
  "CreationTime": "2023-10-12T12:34:56Z",
  "UpdateTime": "2023-10-12T12:34:56Z"
}
```

## Response Codes

|Code|Description|
|----|-----------|
|200|OK - Successful authentication|
|400|Bad Request - Failed to parse request|
|500|Internal Server Error - Database or server error|
