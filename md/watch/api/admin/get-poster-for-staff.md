# Get the picture

Returns the frame that stands for the message’s recording, before it is published too. Only those who may watch the recording get it.

`GET /api/v1/churches/{church}/admin/media/{id}/poster`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `recording` in the query | Which recording: the one it plays, or the one waiting to replace it. One of `current`, `replacement`. It is `current` if you leave it out. |
| `Range` header | One range of bytes to return. |
| `If-Modified-Since` header | The `Last-Modified` of the copy you have. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

### 200

The picture. It is `image/jpeg`.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `private, no-store`. |

### 206

The bytes asked for with `Range`. It is `image/jpeg`.

### 304

The file has not changed since `If-Modified-Since`.

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | `recording` is neither `current` nor `replacement`. Answered in plain text. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), or their role is limited to some campuses and this is not theirs alone (`campus_limited`). |
| `404 not_found`  | There is no such church or message, or there is no picture until its recording is processed. |
| `416`  | The file has no such range. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve/poster" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve/poster",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve/poster"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

400:

```
Failed to deserialize query string: recording: unknown variant `old`, expected `current` or `replacement`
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
    "message": "It has no picture yet."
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
