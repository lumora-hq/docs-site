# Delete a clip

Removes a clip and its file. This cannot be undone.

`DELETE /api/v1/churches/{church}/admin/media/{id}/clips/{clip}`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `clip` in the path, required | The clip’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The clip is gone.

| Field | What it is |
|---|---|
| `id` text | The clip’s id. |
| `removed` true or false | Always `true`. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church, message or clip. |
| `409 deleted`  | The message is deleted. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X DELETE "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/grace/clips/01a28630-1d0e-7b56-9c1f-7a40e2d3b915" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/grace/clips/01a28630-1d0e-7b56-9c1f-7a40e2d3b915",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "DELETE",
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/grace/clips/01a28630-1d0e-7b56-9c1f-7a40e2d3b915"

var request = URLRequest(url: url.url!)
request.httpMethod = "DELETE"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "01a28630-1d0e-7b56-9c1f-7a40e2d3b915",
  "removed": true
}
```

401:

```
{
  "error": {
    "code": "unauthorized",
    "message": "Log in first."
  }
}
```

403:

```
{
  "error": {
    "code": "forbidden",
    "message": "This needs one of these roles at the church: owner, administrator, media_manager, owner, administrator, publisher."
  }
}
```

404:

```
{
  "error": {
    "code": "not_found",
    "message": "No such clip."
  }
}
```

409:

```
{
  "error": {
    "code": "deleted",
    "message": "This message is deleted. Bring it back first."
  }
}
```

500:

```
{
  "error": {
    "code": "internal",
    "message": "Something went wrong on the server."
  }
}
```
