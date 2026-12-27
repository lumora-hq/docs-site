# Read what is supported

Says which parts of SCIM this server has: changing with PATCH, and filters. It has no bulk calls, sorting, passwords or ETags.

`GET /scim/v2/{church}/ServiceProviderConfig`

A directory’s token

**A good way to test a connection.** It changes nothing, and answers `401` if the token is wrong.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and the directory’s token. |

## Response

`200`. What is supported.

## Errors

[What an error looks like](/platform/errors) is the same everywhere.

| Code | When |
|---|---|
| `401`  | The token is missing, wrong or replaced, or the directory is turned off. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl "https://watch.harborlight.example/scim/v2/harbor-light/ServiceProviderConfig" \
  -H "Authorization: Bearer lw_scim_…"
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/ServiceProviderConfig",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  headers: {
    "Authorization": "Bearer lw_scim_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/scim/v2/harbor-light/ServiceProviderConfig"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:ServiceProviderConfig"
  ],
  "patch": {
    "supported": true
  },
  "bulk": {
    "supported": false,
    "maxOperations": 0,
    "maxPayloadSize": 0
  },
  "filter": {
    "supported": true,
    "maxResults": 200
  },
  "changePassword": {
    "supported": false
  },
  "sort": {
    "supported": false
  },
  "etag": {
    "supported": false
  },
  "authenticationSchemes": [
    {
      "type": "oauthbearertoken",
      "name": "Bearer token",
      "description": "The token that Lumora showed when the directory was connected.",
      "primary": true
    }
  ],
  "meta": {
    "resourceType": "ServiceProviderConfig",
    "location": "https://watch.harborlight.example/scim/v2/harbor-light/ServiceProviderConfig"
  }
}
```

401:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "401",
  "detail": "This is no directory’s token for this address."
}
```
