# Complete an upload

Checks a file whose bytes have all arrived, and makes a recording of it. Use it for an upload that gave no checksum when it started. It takes a token or the upload’s pass.

`POST /api/v1/churches/{church}/uploads/{id}/complete`

Needs a login · Owner · Administrator · Media manager

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The upload’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON. One of the two. Leave both out to ask again with what was given before.

| Field | What it is |
|---|---|
| `parts_sha256` text, or null | The SHA-256, in hex, of the SHA-256s of the file’s parts one after another, 32 bytes each. Cut the file into parts of `part_bytes`. |
| `checksum_sha256` text, or null | The whole file’s SHA-256, in hex. |

## Response

### 200

The upload is complete. Also when it was already.

| Field | What it is |
|---|---|
| `Lumora-Asset-Id` header | The id of the recording it became. Only once it is complete. |
| `Cache-Control` header | Always `no-store`. |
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

### 202

The check takes longer than a few seconds and goes on by itself. Get the upload until its `state` is `completed` or `failed`.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `no-store`. |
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
| `400 bad_request`  | A digest is not 64 hexadecimal digits, differs from one given before, or was never given. Also for a body that is not JSON or does not fit the fields. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. An upload’s pass that has ended also gets this. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), a pass is used from a page that is not the church’s web console (`forbidden`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or upload. |
| `409 conflict`  | Bytes are missing (`conflict`), or the message is deleted (`deleted`). |
| `410 gone`  | The upload has expired, failed or been cancelled. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `422 rejected`  | The file does not match its checksum, or is not a video. The upload has failed and its bytes are removed. |
| `423 locked`  | Another request is still sending to this upload. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4/complete" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "checksum_sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4/complete",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "checksum_sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4/complete"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "checksum_sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
}
"""#.utf8)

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

202:

```
{
  "id": "01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4",
  "state": "receiving",
  "checking": true,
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
  "asset": null
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "A SHA-256 is 64 hexadecimal digits, for the whole file or for its parts."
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

409:

```
{
  "error": {
    "code": "conflict",
    "message": "2254857830 of 6012954214 bytes have arrived. Send the rest first."
  }
}
```

410:

```
{
  "error": {
    "code": "gone",
    "message": "This upload has ended. Start a new one."
  }
}
```

413:

```
Failed to buffer the request body: length limit exceeded
```

422:

```
{
  "error": {
    "code": "rejected",
    "message": "This doesn't look like a video file the server can read (MP4, MOV, MKV, WebM or MPEG-TS)."
  }
}
```

423:

```
{
  "error": {
    "code": "locked",
    "message": "Another request is sending to this upload."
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
