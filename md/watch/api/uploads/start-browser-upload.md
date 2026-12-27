# Start a browser upload

Starts an upload for a message and returns a pass, so that a web page can send the file without holding the person’s token. The file’s checksum is given at the end.

`POST /api/v1/churches/{church}/admin/media/{id}/uploads`

Needs a login · Owner · Administrator · Media manager

**What the pass opens.** This one upload and nothing else. It ends after 12 hours, when another is given, or when the person logs out or loses the role. Only the church’s web console may use it from a page.

**When an upload expires.** A day after its last bytes. The server then removes what had arrived.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `length` number, required | The file’s size in bytes, at most 100 GiB. |
| `filename` text, or null | Its name, shown to people. At most 255 characters are kept. |
| `replace` true or false | `true` gives up what is still being sent for this message, and removes it. It is `false` if you leave it out. |

## Response

`201`. The upload was started.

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
| `400 bad_request`  | `length` is not more than 0. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 conflict`  | A recording is being sent for the message already (`conflict`), or the message is deleted (`deleted`). |
| `413 too_large`  | The file is larger than 100 GiB. The body is larger than 2 MiB (answered in plain text). |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/carols-east/uploads" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "length": 6012954214,
  "filename": "carols-east-final.mov"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/carols-east/uploads",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "length": 6012954214,
    "filename": "carols-east-final.mov"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/carols-east/uploads"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "length": 6012954214,
  "filename": "carols-east-final.mov"
}
"""#.utf8)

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
    "offset": 0,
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

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "Say how long the file is, in bytes, in length."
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
    "message": "No such media item."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "A recording is being sent for this already. Go on with that one, or give it up."
  }
}
```

413:

```
{
  "error": {
    "code": "too_large",
    "message": "That file is larger than the server takes."
  }
}
```

415:

```
Expected request with `Content-Type: application/json`
```

422:

```
Failed to deserialize the JSON body into the target type: missing field `length` at line 1 column 2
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
