# Delete a message

Marks a message as deleted. Viewers stop seeing it at once, and staff can bring it back for 30 days.

`DELETE /api/v1/churches/{church}/admin/media/{id}`

Needs a login · Owner · Administrator · Media manager

**What goes, and when.** After 30 days the server deletes the message, its recordings and all that was made of them, and its place in collections, saved lists and histories. A recording that another message uses stays. This cannot be undone.

**Playback.** New playback is refused at once. Links given out before stop working within 15 seconds.

**Two people at once.** Send the `version` you read as `expected_version`. If someone has changed the message since, the answer is `409` with `version_moved` and nothing is written. Left out, there is no check.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `expected_version` in the query, number | The `version` you read. If it has moved, nothing is written. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The message is marked as deleted.

| Field | What it is |
|---|---|
| `id` text | The message’s id. |
| `version` number | Its version now. |
| `deleted` object | When it was deleted. |
| `deleted.at` time | When it was deleted. |
| `deleted.gone_at` time | From when the server deletes it for good. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | `expected_version` is not a number. Answered in plain text. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 deleted`  | The message is deleted already (`deleted`), or has changed since you read it (`version_moved`). |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -G -X DELETE "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve" \
  --data-urlencode "expected_version=4" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve",
  "https://watch.harborlight.example"
);
url.searchParams.set("expected_version", "4");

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
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve"
url.queryItems = [
  .init(name: "expected_version", value: "4"),
]

var request = URLRequest(url: url.url!)
request.httpMethod = "DELETE"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "christmas-eve",
  "version": 6,
  "deleted": {
    "at": "2026-12-26T09:30:00Z",
    "gone_at": "2027-01-25T09:30:00Z"
  }
}
```

400:

```
Failed to deserialize query string: expected_version: invalid digit found in string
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
