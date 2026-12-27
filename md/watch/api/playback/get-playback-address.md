# Get a playback address

Says where to play a message or a live service from, as an HLS address. Name one of the two. Anything for members only needs a member’s token, and gets an address that stops working after some hours.

`POST /api/v1/churches/{church}/playback`

Login optional

**How long it works.** A message’s address for members works for the message’s length plus two hours, 12 hours at most. A live event’s works until two hours after it is due to end. Ask again for a new one.

**In the player.** The address covers the video, sound, captions and preview pictures. The player needs no token.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `media_item_id` text | The message’s id. |
| `live_event_id` text | The live event’s id. |

## Response

`200`. Where to play it from.

| Field | What it is |
|---|---|
| `Cache-Control` header | `private, no-store` for an address that expires, otherwise `no-cache`. |
| `kind` text | What it is. One of `media_item`, `live_event`. |
| `visibility` text | Who may watch it. One of `public`, `unlisted`, `members`. |
| `hls_url` text | The playlist’s path from the server’s root. |
| `url` text | The same as a full URL. |
| `expires_at` time, or null | When the address stops working. It is `null` when it does not. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The body names neither a message nor a live event, or both. A body that is not valid JSON gets plain text. |
| `401 unauthorized`  | It is for members only and no token was sent, or the token is not valid here. |
| `403 church_suspended`  | The church is suspended, and this is for members only. Only someone logged in there is told. |
| `404 not_found`  | There is no such church, message or live event, or the message may not be watched now. |
| `409 conflict`  | The live event has no stream yet. |
| `415`  | The body was not sent as `application/json`. The answer is plain text. |
| `422`  | The body is JSON, but a field is missing or has the wrong type. The answer is plain text. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/playback" \
  -H "Content-Type: application/json" \
  -d '{
  "media_item_id": "advent-3"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/playback",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "media_item_id": "advent-3"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/playback"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "media_item_id": "advent-3"
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "kind": "media_item",
  "visibility": "members",
  "hls_url": "signed/1797800000.3.Qk9…/harbor-light/0193…/hls/master.m3u8",
  "url": "http://127.0.0.1:8481/signed/1797800000.3.Qk9…/harbor-light/0193…/hls/master.m3u8",
  "expires_at": "2026-12-20T20:53:20Z"
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "Name one media_item_id or one live_event_id."
  }
}
```

401:

```
{
  "error": {
    "code": "unauthorized",
    "message": "Log in as a member of the church to watch this."
  }
}
```

403:

```
{
  "error": {
    "code": "church_suspended",
    "message": "This church is suspended. What it has published can still be watched, but nothing can be added, changed or published until it is turned on again."
  }
}
```

404:

```
{
  "error": {
    "code": "not_found",
    "message": "That message isn't available to watch."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "This service isn't live yet."
  }
}
```

415:

```
Expected request with `Content-Type: application/json`
```

422:

```
Failed to deserialize the JSON body into the target type: media_item_id: invalid type: integer `3`, expected a string at line 1 column 19
```
