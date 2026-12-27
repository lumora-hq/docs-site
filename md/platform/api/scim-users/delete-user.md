# Remove a person

Forgets someone, and takes them out of the church as turning them off does.

`DELETE /scim/v2/{church}/Users/{id}`

A directory’s token

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The person’s id, as Lumora answered it. |
| `Authorization` header, required | `Bearer` and the directory’s token. |

## Response

`204`. They are gone.

## Errors

[What an error looks like](/platform/errors) is the same everywhere.

| Code | When |
|---|---|
| `401`  | The token is missing, wrong or replaced, or the directory is turned off. |
| `403`  | They are an owner of the church. An owner is taken out in Lumora. |
| `404`  | This directory has named nobody by that id. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl -X DELETE "https://watch.harborlight.example/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801" \
  -H "Authorization: Bearer lw_scim_…"
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801",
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
url.path = "/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801"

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
  "detail": "This directory has named nobody by that id."
}
```
