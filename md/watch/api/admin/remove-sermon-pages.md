# Remove sermon pages

Removes a message’s sermon pages and deletes the file at once. The message and its recording stay as they are.

`DELETE /api/v1/churches/{church}/admin/media/{id}/sermon-pages`

Needs a login · Owner · Administrator · Media manager

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `id` in the query | The pages you mean. If others are there by now, nothing is removed. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`204`. They are gone.

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message, or it has no sermon pages. |
| `409 version_moved`  | The message is deleted (`deleted`), or other pages have taken the place of those you named (`version_moved`). |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -G -X DELETE "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages" \
  --data-urlencode "id=01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages",
  "https://watch.harborlight.example"
);
url.searchParams.set("id", "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa");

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
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages"
url.queryItems = [
  .init(name: "id", value: "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa"),
]

var request = URLRequest(url: url.url!)
request.httpMethod = "DELETE"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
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
    "message": "This needs one of these roles at the church: owner, administrator, media_manager."
  }
}
```

404:

```
{
  "error": {
    "code": "not_found",
    "message": "It has no sermon pages."
  }
}
```

409:

```
{
  "error": {
    "code": "version_moved",
    "message": "Someone changed this while you were looking at it. Nothing was saved: read it again."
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
