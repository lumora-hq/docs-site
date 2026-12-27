# Send bytes

Sends the next bytes of an upload. When the last byte arrives, the server checks the file and makes a recording of it. It takes a token or the upload’s pass.

`PATCH /api/v1/churches/{church}/uploads/{id}`

Needs a login · Owner · Administrator · Media manager

**Resuming.** What arrives before a dropped connection is kept. Ask for the offset, then go on from there.

**Replacing a recording.** A message whose recording is already processed keeps playing it until the new one is processed too.

**If the last step is refused.** When the message is no longer yours to change, or the church is suspended, the whole file waits. Send an empty `PATCH` at its end to finish later.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The upload’s id. |
| `Tus-Resumable` header | The tus version. Tus clients send it. The server does not check it. |
| `Upload-Offset` header, number, required | Where these bytes go: exactly how many have arrived. |
| `Upload-Checksum` header | `sha256`, a space, and the base64 SHA-256 of this request’s bytes. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as `application/offset+octet-stream`.

## Response

`204`. The bytes arrived.

| Field | What it is |
|---|---|
| `Upload-Offset` header | How many bytes have arrived. |
| `Lumora-Asset-Id` header | The id of the recording it became. Only once it is complete. |
| `Tus-Resumable` header | The tus version. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | `Upload-Offset` is missing, or `Upload-Checksum` cannot be read or is not SHA-256. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. An upload’s pass that has ended also gets this. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), a pass is used from a page that is not the church’s web console (`forbidden`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or upload. |
| `409 conflict`  | `Upload-Offset` is not how much has arrived, or the upload is complete (`conflict`), or the message is deleted (`deleted`). |
| `410 gone`  | The upload has expired, failed or been cancelled. |
| `413 too_large`  | There are more bytes than `Upload-Length` said. |
| `415 unsupported_media_type`  | The `Content-Type` is not `application/offset+octet-stream`. |
| `422 rejected`  | The whole file does not match its checksum, or is not a video. The upload has failed and its bytes are removed. |
| `423 locked`  | Another request is sending to this upload, or it is being checked. |
| `460`  | The bytes do not match `Upload-Checksum`. They are thrown away, so send them again. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -i -X PATCH "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Upload-Offset: 2254857830" \
  -H "Content-Type: application/offset+octet-stream" \
  --data-binary @part.bin
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PATCH",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Upload-Offset": "2254857830",
    "Content-Type": "application/offset+octet-stream",
  },
  body: part,
});
if (!answer.ok) throw new Error(await answer.text());
const value = answer.headers.get("Upload-Offset");
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4"

var request = URLRequest(url: url.url!)
request.httpMethod = "PATCH"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("2254857830", forHTTPHeaderField: "Upload-Offset")
request.setValue("application/offset+octet-stream", forHTTPHeaderField: "Content-Type")
request.httpBody = part

let (_, answer) = try await URLSession.shared
  .data(for: request)
let value = (answer as? HTTPURLResponse)?
  .value(forHTTPHeaderField: "Upload-Offset")
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "Say where these bytes go in Upload-Offset."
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
    "message": "This upload is at byte 2254857830, not 0."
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
{
  "error": {
    "code": "too_large",
    "message": "That is more than Upload-Length."
  }
}
```

415:

```
{
  "error": {
    "code": "unsupported_media_type",
    "message": "Send the bytes as application/offset+octet-stream."
  }
}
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

460:

```
Checksum mismatch: send these bytes again.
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
