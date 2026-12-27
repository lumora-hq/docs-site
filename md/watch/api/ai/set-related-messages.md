# Set related messages

Sets staff’s own choice of messages like this one. Send `[]` to show none, or `null` to go back to what is worked out. It works with the AI off.

`PUT /api/v1/churches/{church}/admin/media/{id}/related`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

## Response

`200`. The choice is set.

| Field | What it is |
|---|---|
| `id` text | The message’s id. |
| `choice` list of text, or null | Staff’s choice, in order. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | The body is not JSON. Answered in plain text. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 deleted`  | The message is deleted. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422 rejected`  | There are more than 8, or one is not the church’s, is deleted, is there twice or is the message itself. JSON that does not fit the fields is answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/test-service/related" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '[
  "spurgeon-191-excerpt"
]'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/test-service/related",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify([
    "spurgeon-191-excerpt"
  ]),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/test-service/related"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
[
  "spurgeon-191-excerpt"
]
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "test-service",
  "choice": [
    "spurgeon-191-excerpt"
  ]
}
```

400:

```
Failed to parse the request body as JSON: EOF while parsing an object at line 1 column 1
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

413:

```
Failed to buffer the request body: length limit exceeded
```

415:

```
Expected request with `Content-Type: application/json`
```

422:

```
{
  "error": {
    "code": "rejected",
    "message": "There is no media item “grace”."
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
