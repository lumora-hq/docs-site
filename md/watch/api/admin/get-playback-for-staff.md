# Watch before publishing

Returns a link to watch a message’s recording, published or not. Use it to check a recording before viewers get it.

`POST /api/v1/churches/{church}/admin/media/{id}/playback`

Needs a login · Owner · Administrator · Media manager · Publisher

**How long the link works.** For the recording’s length and an hour, six hours at most. It ends sooner if the person logs out or may no longer watch the message, within 15 seconds.

**Do not share the link.** Whoever has it can watch until it ends. It covers this one recording, with its approved captions.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON. May be left out for the current recording.

| Field | What it is |
|---|---|
| `recording` text | The recording it plays, or the one waiting to replace it. One of `current`, `replacement`. It is `current` if you leave it out. |

## Response

`200`. Where to play it from.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `private, no-store`. |
| `media_item_id` text | The message’s id. |
| `recording` text | Which recording this is. One of `current`, `replacement`. |
| `asset_id` text | The recording’s id. |
| `duration_ms` number, or null | How long it is, in milliseconds. |
| `hls_url` text | The HLS playlist, relative to the server’s root. |
| `url` text | The same, as a full address. |
| `expires_at` time | When the link stops working. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The body is not JSON, or does not fit the fields. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 conflict`  | There is no such recording, it is not processed yet (`conflict`), or the message is deleted (`deleted`). |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve/playback" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "recording": "current"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve/playback",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "recording": "current"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve/playback"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "recording": "current"
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "media_item_id": "christmas-eve",
  "recording": "current",
  "asset_id": "01a2861b-faa8-7094-b403-1641f47478aa",
  "duration_ms": 3720000,
  "hls_url": "signed/p.1798161120.01a27f10-3c52-7a41-8e0b-52f7c1d94a60.christmas-eve.Qk9mZ2x1/harbor-light/01a2861b-faa8-7094-b403-1641f47478aa/hls/master.m3u8",
  "url": "http://127.0.0.1:8481/signed/p.1798161120.01a27f10-3c52-7a41-8e0b-52f7c1d94a60.christmas-eve.Qk9mZ2x1/harbor-light/01a2861b-faa8-7094-b403-1641f47478aa/hls/master.m3u8",
  "expires_at": "2026-12-25T01:12:00Z"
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
    "code": "conflict",
    "message": "That recording hasn't been processed yet."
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
