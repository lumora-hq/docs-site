# Unpublish a message

Takes a published message down, or takes back one that is scheduled. A scheduled one that was not out yet goes back to the state it had before.

`POST /api/v1/churches/{church}/admin/media/{id}/unpublish`

Needs a login · Owner · Administrator · Publisher

**Two people at once.** Send the `version` you read as `expected_version`. If someone has changed the message since, the answer is `409` with `version_moved` and nothing is written. Left out, there is no check.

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
| `expected_version` number | The `version` you read. If it has moved, nothing is written. |

## Response

`200`. The message is taken back.

| Field | What it is |
|---|---|
| `id` text | The message’s id. |
| `publish_state` text | Its state now. One of `draft`, `in_review`, `scheduled`, `published`, `unpublished`. |
| `version` number | Its version now. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The body is not JSON, or does not fit the fields. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 conflict`  | The message is neither published nor scheduled (`conflict`), has changed since you read it (`version_moved`), or is deleted (`deleted`). |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve/unpublish" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "expected_version": 4
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve/unpublish",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "expected_version": 4
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve/unpublish"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "expected_version": 4
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "christmas-eve",
  "publish_state": "unpublished",
  "version": 6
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
    "message": "No such media item."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "It is not out, and it is not scheduled: there is nothing to take back."
  }
}
```

413:

```
Failed to buffer the request body: length limit exceeded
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
