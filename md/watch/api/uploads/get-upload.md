# Get an upload

Returns an upload’s state and, once it is complete, the recording it became. Use it to follow a recording through processing. It takes a token or the upload’s pass.

`GET /api/v1/churches/{church}/uploads/{id}`

Needs a login · Owner · Administrator · Media manager

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The upload’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The upload.

| Field | What it is |
|---|---|
| `id` text | The upload’s id. |
| `state` text | Where it is. `receiving` is still being sent. Also `completed`, `failed`, `expired`, `cancelled`. |
| `checking` true or false | Whether the server is reading the whole file now, to check it. |
| `filename` text, or null | The file’s name, shown to people. |
| `file_name` text, or null | The same as `filename`, under its older name. |
| `length` number | The whole file’s size in bytes. |
| `offset` number | How many bytes have arrived. |
| `media_item_id` text, or null | The message it is a recording of. |
| `created_at` time | When it was started. |
| `expires_at` time | When it expires unless more bytes arrive. |
| `started_by` object, or null | Who started it. `null` when that is not known. |
| `started_by.id` text | The person’s id. |
| `started_by.name` text, or null | The person’s name. |
| `error` text, or null | Why it failed. |
| `asset` object, or null | The recording it became. `null` until it is complete. |
| `asset.id` text | The recording’s id. |
| `asset.state` text | How far processing is. Also `receiving`, `received`, `probing`, `ready`, `failed`, `deleted`. |
| `asset.error` text, or null | Why processing failed. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. An upload’s pass that has ended also gets this. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), a pass is used from a page that is not the church’s web console (`forbidden`), or a pass is used and the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or upload. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4",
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
url.path = "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4",
  "state": "completed",
  "checking": false,
  "filename": "carols-east-final.mov",
  "file_name": "carols-east-final.mov",
  "length": 6012954214,
  "offset": 6012954214,
  "media_item_id": "carols-east",
  "created_at": "2026-12-26T16:02:11Z",
  "expires_at": "2026-12-27T16:20:40Z",
  "started_by": {
    "id": "u-ruth",
    "name": "Ruth Lindqvist"
  },
  "error": null,
  "asset": {
    "id": "01a3b7c2-90ab-7e13-b6d8-1c5f2e7a4430",
    "state": "received",
    "error": null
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
    "message": "No such upload."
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
