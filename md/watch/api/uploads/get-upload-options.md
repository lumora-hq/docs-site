# Get upload options

Says which parts of the tus protocol the server supports and how large a file may be. It needs no login.

`OPTIONS /api/v1/churches/{church}/uploads`

No login needed

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |

## Response

`204`. What the server supports, in the headers.

| Field | What it is |
|---|---|
| `Tus-Version` header | The tus version spoken. |
| `Tus-Extension` header | The tus extensions supported. |
| `Tus-Max-Size` header | The largest file, in bytes: 100 GiB. |
| `Tus-Checksum-Algorithm` header | The checksum `Upload-Checksum` takes. |
| `Tus-Resumable` header | The tus version. |

cURL:

```
curl -i -X OPTIONS "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "OPTIONS",
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/uploads"

var request = URLRequest(url: url.url!)
request.httpMethod = "OPTIONS"

let (data, _) = try await URLSession.shared
  .data(for: request)
```
