# List clips

Lists a message’s approved clips, in the order they were said. Only staff can see them.

`GET /api/v1/churches/{church}/admin/media/{id}/clips`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The clips.

| Field | What it is |
|---|---|
| `media_item_id` text | The message’s id. |
| `clips` list | The clips. |
| `clips[].id` text | The clip’s id. |
| `clips[].title` text | Its title. |
| `clips[].start_ms` number | Where it starts, in milliseconds. |
| `clips[].end_ms` number | Where it ends, in milliseconds. |
| `clips[].state` text | Only a `ready` one has a file. Also `cutting`, `failed`. |
| `clips[].size_bytes` number, or null | The file’s size in bytes, once it is ready. |
| `clips[].video_uri` text | Where the file is, once it is ready. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), or their role allows it only after a second step (`second_step_required`). |
| `404 not_found`  | There is no such church or message. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/grace/clips" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/grace/clips",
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
url.path = "/api/v1/churches/harbor-light/admin/media/grace/clips"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "media_item_id": "grace",
  "clips": [
    {
      "id": "01a28630-1d0e-7b56-9c1f-7a40e2d3b915",
      "title": "Not made of stone",
      "start_ms": 818120,
      "end_ms": 849700,
      "state": "ready",
      "size_bytes": 9120331,
      "video_uri": "api/v1/churches/harbor-light/admin/media/grace/clips/01a28630-1d0e-7b56-9c1f-7a40e2d3b915/video.mp4"
    }
  ]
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

500:

```
{
  "error": {
    "code": "internal",
    "message": "Something went wrong on the server."
  }
}
```
