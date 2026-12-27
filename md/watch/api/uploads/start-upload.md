# Start an upload

Starts a resumable upload with the tus protocol. Send the bytes to the address in `Location`.

`POST /api/v1/churches/{church}/uploads`

Needs a login · Owner · Administrator · Media manager

**When an upload expires.** A day after its last bytes. The server then removes what had arrived.

**Limited to campuses.** Someone whose role is for some campuses can only upload for a message that belongs to theirs alone, so `media_item_id` is needed.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Tus-Resumable` header | The tus version. Tus clients send it. The server does not check it. |
| `Upload-Length` header, number, required | The whole file’s size in bytes, at most 100 GiB. |
| `Upload-Metadata` header, required | Comma-separated pairs of a key and a base64 value. `checksum_sha256`, the whole file’s SHA-256 in hex, is required. `filename` is shown to people. `media_item_id` is the message it is a recording of. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`201`. The upload was started.

| Field | What it is |
|---|---|
| `Location` header | Where to send the bytes. |
| `Upload-Offset` header | How many bytes have arrived. |
| `Upload-Expires` header | When the upload expires unless more bytes arrive, as an HTTP date. |
| `Tus-Resumable` header | The tus version. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | `Upload-Length` or the checksum is missing, `Upload-Metadata` cannot be read, or there is no such message. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church. |
| `409 deleted`  | The message is deleted. |
| `413 too_large`  | The file is larger than 100 GiB. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -i -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Upload-Length: 6012954214" \
  -H "Upload-Metadata: filename Y2Fyb2xzLWVhc3QtZmluYWwubW92,media_item_id Y2Fyb2xzLWVhc3Q=,checksum_sha256 OWY4NmQwODE4ODRjN2Q2NTlhMmZlYWEwYzU1YWQwMTVhM2JmNGYxYjJiMGI4MjJjZDE1ZDZjMTViMGYwMGEwOA=="
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Upload-Length": "6012954214",
    "Upload-Metadata": "filename Y2Fyb2xzLWVhc3QtZmluYWwubW92,media_item_id Y2Fyb2xzLWVhc3Q=,checksum_sha256 OWY4NmQwODE4ODRjN2Q2NTlhMmZlYWEwYzU1YWQwMTVhM2JmNGYxYjJiMGI4MjJjZDE1ZDZjMTViMGYwMGEwOA==",
  },
});
if (!answer.ok) throw new Error(await answer.text());
const value = answer.headers.get("Location");
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/uploads"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("6012954214", forHTTPHeaderField: "Upload-Length")
request.setValue("filename Y2Fyb2xzLWVhc3QtZmluYWwubW92,media_item_id Y2Fyb2xzLWVhc3Q=,checksum_sha256 OWY4NmQwODE4ODRjN2Q2NTlhMmZlYWEwYzU1YWQwMTVhM2JmNGYxYjJiMGI4MjJjZDE1ZDZjMTViMGYwMGEwOA==", forHTTPHeaderField: "Upload-Metadata")

let (_, answer) = try await URLSession.shared
  .data(for: request)
let value = (answer as? HTTPURLResponse)?
  .value(forHTTPHeaderField: "Location")
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "Give the whole file's SHA-256, in hex, as checksum_sha256 in Upload-Metadata."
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
    "message": "No such church."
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

413:

```
{
  "error": {
    "code": "too_large",
    "message": "That file is larger than the server takes."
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
