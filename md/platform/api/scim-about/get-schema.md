# Read one kind’s attributes

Reads the attributes of people, or of groups.

`GET /scim/v2/{church}/Schemas/{id}`

A directory’s token

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and the directory’s token. |
| `id` in the path, required | The schema’s id, `urn:ietf:params:scim:schemas:core:2.0:User` or the same with `Group`. |

## Response

`200`. The description, with all of its attributes. The example shows the first.

## Errors

[What an error looks like](/platform/errors) is the same everywhere.

| Code | When |
|---|---|
| `401`  | The token is missing, wrong or replaced, or the directory is turned off. |
| `404`  | There is none by that id. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl "https://watch.harborlight.example/scim/v2/harbor-light/Schemas/urn:ietf:params:scim:schemas:core:2.0:User" \
  -H "Authorization: Bearer lw_scim_…"
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Schemas/urn:ietf:params:scim:schemas:core:2.0:User",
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
url.path = "/scim/v2/harbor-light/Schemas/urn:ietf:params:scim:schemas:core:2.0:User"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Schema"
  ],
  "id": "urn:ietf:params:scim:schemas:core:2.0:User",
  "name": "User",
  "description": "User Account",
  "attributes": [
    {
      "name": "userName",
      "type": "string",
      "multiValued": false,
      "description": "Their name in the directory, which no other person of it has.",
      "required": true,
      "mutability": "readWrite",
      "returned": "default",
      "caseExact": false,
      "uniqueness": "server"
    }
  ]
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
