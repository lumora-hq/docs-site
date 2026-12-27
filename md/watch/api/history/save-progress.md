# Save watch progress

Keeps where the person is in a message. Send it every so often while the message plays, and once when it stops.

`PUT /api/v1/churches/{church}/me/progress/{media_item_id}`

Needs a login

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `media_item_id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `position_ms` number, required | Where they are, in milliseconds. It is kept within the message’s length. |
| `completed` true or false, or null | Whether they finished it. Without it, the last minute or the last twentieth of the message counts as finished. |
| `device` text, or null | What they are watching on. Up to 60 characters are kept. |

## Response

`200`. What was kept.

| Field | What it is |
|---|---|
| `media_item_id` text | The message’s id. |
| `position_ms` number | Where they got to, in milliseconds. |
| `completed` true or false | Whether they finished it. |
| `updated_at` time | When it was last saved, by the server’s clock. |
| `device` text | What they watched on. Empty when it is not known. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | The body is not valid JSON. The answer is plain text. |
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |
| `404 not_found`  | There is no such church or message, or the message may not be watched now. |
| `415`  | The body was not sent as `application/json`. The answer is plain text. |
| `422`  | The body is JSON, but a field is missing or has the wrong type. The answer is plain text. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/me/progress/advent-3" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "position_ms": 1274000,
  "completed": false,
  "device": "Apple TV"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me/progress/advent-3",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "position_ms": 1274000,
    "completed": false,
    "device": "Apple TV"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/me/progress/advent-3"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "position_ms": 1274000,
  "completed": false,
  "device": "Apple TV"
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "media_item_id": "advent-3",
  "position_ms": 1274000,
  "completed": false,
  "updated_at": "2026-12-17T15:00:00Z",
  "device": "Apple TV"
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

404:

```
{
  "error": {
    "code": "not_found",
    "message": "No such media item."
  }
}
```

415:

```
Expected request with `Content-Type: application/json`
```

422:

```
Failed to deserialize the JSON body into the target type: missing field `position_ms` at line 1 column 19
```
