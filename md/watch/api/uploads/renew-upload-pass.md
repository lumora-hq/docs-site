# Renew a pass

Gives a new pass for an upload that is still under way, so it can go on after a reload or on another computer. It needs a token. The pass before it ends.

`POST /api/v1/churches/{church}/uploads/{id}/pass`

Needs a login · Owner · Administrator · Media manager

**What the pass opens.** This one upload and nothing else. It ends after 12 hours, when another is given, or when the person logs out or loses the role. Only the church’s web console may use it from a page.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The upload’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`201`. The new pass.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `no-store`. |
| `upload` object | The upload. |
| `upload.id` text | The upload’s id. |
| `upload.state` text | Where it is. `receiving` is still being sent. Also `completed`, `failed`, `expired`, `cancelled`. |
| `upload.checking` true or false | Whether the server is reading the whole file now, to check it. |
| `upload.filename` text, or null | The file’s name, shown to people. |
| `upload.file_name` text, or null | The same as `filename`, under its older name. |
| `upload.length` number | The whole file’s size in bytes. |
| `upload.offset` number | How many bytes have arrived. |
| `upload.media_item_id` text, or null | The message it is a recording of. |
| `upload.created_at` time | When it was started. |
| `upload.expires_at` time | When it expires unless more bytes arrive. |
| `upload.started_by` object, or null | Who started it. `null` when that is not known. |
| `upload.started_by.id` text | The person’s id. |
| `upload.started_by.name` text, or null | The person’s name. |
| `upload.error` text, or null | Why it failed. |
| `upload.asset` object, or null | The recording it became. `null` until it is complete. |
| `upload.asset.id` text | The recording’s id. |
| `upload.asset.state` text | How far processing is. Also `receiving`, `received`, `probing`, `ready`, `failed`, `deleted`. |
| `upload.asset.error` text, or null | Why processing failed. |
| `url` text | The full address to send the bytes to. |
| `pass` text | The pass. Send it as `Authorization: Bearer <pass>`. It is told only once. |
| `pass_expires_at` time | When the pass ends, 12 hours on. |
| `part_bytes` number | The size of the parts for `parts_sha256`, in bytes. |
| `send_at_most` number | A suggested size for one request, in bytes. It is not a limit. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or upload. |
| `409 deleted`  | The message is deleted. |
| `410 gone`  | The upload is complete, or has expired, failed or been cancelled. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4/pass" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4/pass",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4/pass"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

201:

```
{
  "upload": {
    "id": "01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4",
    "state": "receiving",
    "checking": false,
    "filename": "carols-east-final.mov",
    "file_name": "carols-east-final.mov",
    "length": 6012954214,
    "offset": 2254857830,
    "media_item_id": "carols-east",
    "created_at": "2026-12-26T16:02:11Z",
    "expires_at": "2026-12-27T16:20:40Z",
    "started_by": {
      "id": "u-ruth",
      "name": "Ruth Lindqvist"
    },
    "error": null,
    "asset": null
  },
  "url": "https://lumora.example.org/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4",
  "pass": "lw_up_Zk3vQ9sT1xWc7RbN5yHd2LmJ8pGf4KeA6uVo0iXqBtM",
  "pass_expires_at": "2026-12-27T04:02:11Z",
  "part_bytes": 8388608,
  "send_at_most": 67108864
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

409:

```
{
  "error": {
    "code": "deleted",
    "message": "This message is deleted. Bring it back first."
  }
}
```

410:

```
{
  "error": {
    "code": "gone",
    "message": "This upload is complete."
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
