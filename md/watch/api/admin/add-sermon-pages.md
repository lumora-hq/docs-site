# Add sermon pages

Adds the preacher’s pages to a message, as one PDF in the body, or puts others in their place. They are always a draft at first, also in place of pages that were published.

`PUT /api/v1/churches/{church}/admin/media/{id}/sermon-pages`

Needs a login · Owner · Administrator · Media manager

**What the server takes.** A PDF of at most 50 MB and 200 pages, without a password. It keeps the file as you sent it, and gives it out as it is.

**One request.** This isn’t a resumable upload. If it fails, send the file again.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `file_name` in the query | What the file is called, to show to staff. |
| `replaces` in the query | The `id` of the pages this one takes the place of. Needed when the message has some, and refused when it has none. The file before it is deleted. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as `application/pdf`. The file.

## Response

### 200

The pages took the place of those before them. The answer is as for `201`.

### 201

The pages are added, as a draft.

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
| `400 bad_request`  | The file did not arrive whole. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 conflict`  | The message has pages already, and `replaces` is missing (`conflict`); others are there than you named, or none (`version_moved`); or the message is deleted (`deleted`). |
| `413 too_large`  | The file is larger than 50 MB. |
| `415 unsupported_media_type`  | The `Content-Type` is not `application/pdf`. |
| `422 rejected`  | The file can’t be used. It isn’t a PDF, is locked with a password, has no pages or more than 200, or can’t be read. `message` says which. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -G -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages" \
  --data-urlencode "file_name=Christmas Eve.pdf" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/pdf" \
  --data-binary @part.bin
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages",
  "https://watch.harborlight.example"
);
url.searchParams.set("file_name", "Christmas Eve.pdf");

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/pdf",
  },
  body: part,
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve/sermon-pages"
url.queryItems = [
  .init(name: "file_name", value: "Christmas Eve.pdf"),
]

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/pdf", forHTTPHeaderField: "Content-Type")
request.httpBody = part

let (data, _) = try await URLSession.shared
  .data(for: request)
```

201:

```
{
  "id": "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa",
  "state": "draft",
  "file_name": "Christmas Eve.pdf",
  "pages": 6,
  "size_bytes": 1840220,
  "created_at": "2026-12-24T23:02:11Z",
  "published_at": null
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "The PDF did not arrive whole."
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
    "message": "This needs one of these roles at the church: owner, administrator, media_manager."
  }
}
```

404:

```
{
  "error": {
    "code": "not_found",
    "message": "No such media item."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "It has sermon pages already. Say which these replace."
  }
}
```

413:

```
{
  "error": {
    "code": "too_large",
    "message": "That PDF is larger than 50 MB."
  }
}
```

415:

```
{
  "error": {
    "code": "unsupported_media_type",
    "message": "Send the PDF as application/pdf."
  }
}
```

422:

```
{
  "error": {
    "code": "rejected",
    "message": "That PDF is locked with a password. Save it without one, and add it again."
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
