# Publish sermon pages

Lets whoever may see the message read its pages. If the message itself isn’t out yet, they come out with it.

`POST /api/v1/churches/{church}/admin/media/{id}/sermon-pages/publish`

Needs a login · Owner · Administrator · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON. May be left out.

| Field | What it is |
|---|---|
| `id` text | The pages you mean. If others are there by now, nothing is changed. |

## Response

`200`. They are published. Also when they were already.

| Field | What it is |
|---|---|
| `id` text | These pages’ id. Each file has its own. |
| `state` text | `draft`: nobody but staff sees them. `published`: whoever may see the message may read them, once it is out. |
| `file_name` text, or null | What the file was called. Only staff see it. |
| `pages` number | How many pages it has. |
| `size_bytes` number | How large it is, in bytes. |
| `created_at` time | When it was added. |
| `published_at` time, or null | When the pages were published. `null` for a draft. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The body is not JSON, or does not fit the fields. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message, or it has no sermon pages. |
| `409 version_moved`  | The message is deleted (`deleted`), or other pages have taken the place of those you named (`version_moved`). |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages/publish" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "id": "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages/publish",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "id": "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages/publish"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "id": "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa"
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa",
  "state": "published",
  "file_name": "Christmas Eve.pdf",
  "pages": 6,
  "size_bytes": 1840220,
  "created_at": "2026-12-24T23:02:11Z",
  "published_at": "2026-12-24T23:05:40Z"
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "The request is not JSON: EOF while parsing an object at line 1 column 1"
  }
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
    "message": "This needs one of these roles at the church: owner, administrator, publisher."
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
