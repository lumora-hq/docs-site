# Get upload progress

Says how much of an upload has arrived, so a client knows where to go on after a dropped connection. It takes a token or the upload’s pass.

`HEAD /api/v1/churches/{church}/uploads/{id}`

Needs a login · Owner · Administrator · Media manager

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The upload’s id. |
| `Tus-Resumable` header | The tus version. Tus clients send it. The server does not check it. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. How far it is, in the headers. Also for a completed upload.

| Field | What it is |
|---|---|
| `Upload-Offset` header | How many bytes have arrived. |
| `Upload-Length` header | The whole file’s size in bytes. |
| `Upload-Expires` header | When the upload expires unless more bytes arrive, as an HTTP date. |
| `Tus-Resumable` header | The tus version. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401`  | There is no token, or it is unknown, expired, revoked or for another church. An upload’s pass that has ended also gets this. |
| `403`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), a pass is used from a page that is not the church’s web console (`forbidden`), or a pass is used and the church is suspended (`church_suspended`). |
| `404`  | There is no such church or upload. |
| `410`  | The upload has expired, failed or been cancelled. |
| `500`  | Something failed on the server. |

cURL:

```
curl -I "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "HEAD",
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
const value = answer.headers.get("Upload-Offset");
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/uploads/01a3b5f0-6c1e-7d42-9a55-3f0c8e2b71d4"

var request = URLRequest(url: url.url!)
request.httpMethod = "HEAD"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (_, answer) = try await URLSession.shared
  .data(for: request)
let value = (answer as? HTTPURLResponse)?
  .value(forHTTPHeaderField: "Upload-Offset")
```
