# Delete a group

Deletes a group. Its people lose the apps they had only through it. They stay members.

`DELETE /scim/v2/{church}/Groups/{id}`

A directory’s token

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The group’s id, as Lumora answered it. |
| `Authorization` header, required | `Bearer` and the directory’s token. |

## Response

`204`. It is gone.

## Errors

[What an error looks like](/platform/errors) is the same everywhere.

| Code | When |
|---|---|
| `401`  | The token is missing, wrong or replaced, or the directory is turned off. |
| `404`  | This directory keeps no group by that id. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl -X DELETE "https://watch.harborlight.example/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01" \
  -H "Authorization: Bearer lw_scim_…"
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "DELETE",
  headers: {
    "Authorization": "Bearer lw_scim_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01"

var request = URLRequest(url: url.url!)
request.httpMethod = "DELETE"
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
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

404:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "404",
  "detail": "This directory keeps no group by that id."
}
```
