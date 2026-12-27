# Download a clip

Returns a clip’s video as an MP4, named after its title. The clip gives this address as `video_uri`.

`GET /api/v1/churches/{church}/admin/media/{id}/clips/{clip}/video.mp4`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `clip` in the path, required | The clip’s id. |
| `Range` header | One range of bytes to return. |
| `If-Modified-Since` header | The `Last-Modified` of the copy you have. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

### 200

The video. It is `video/mp4`.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `private, no-store`. |
| `Content-Disposition` header | The name to save it under. |

### 206

The bytes asked for with `Range`. It is `video/mp4`.

### 304

The file has not changed since `If-Modified-Since`.

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), or their role allows it only after a second step (`second_step_required`). |
| `404 not_found`  | There is no such church, message or clip. |
| `409 conflict`  | The clip has no file yet. |
| `416`  | The file has no such range. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/grace/clips/01a28630-1d0e-7b56-9c1f-7a40e2d3b915/video.mp4" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/grace/clips/01a28630-1d0e-7b56-9c1f-7a40e2d3b915/video.mp4",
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
url.path = "/api/v1/churches/harbor-light/admin/media/grace/clips/01a28630-1d0e-7b56-9c1f-7a40e2d3b915/video.mp4"

var request = URLRequest(url: url.url!)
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
    "message": "This needs one of these roles at the church: owner, administrator, media_manager, owner, administrator, publisher."
  }
}
```

404:

```
{
  "error": {
    "code": "not_found",
    "message": "No such clip."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "This clip has not been cut yet."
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
