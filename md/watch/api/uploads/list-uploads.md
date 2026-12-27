# List uploads

Lists what is still being sent, newest first, so that a file left half way can be found again.

`GET /api/v1/churches/{church}/uploads`

Needs a login · Owner · Administrator · Media manager

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `media_item_id` in the query | Only uploads for this message. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The uploads. Someone limited to campuses gets only those for their messages.

| Field | What it is |
|---|---|
| `uploads` list | The uploads. |
| `uploads[].id` text | The upload’s id. |
| `uploads[].state` text | Where it is. `receiving` is still being sent. Also `completed`, `failed`, `expired`, `cancelled`. |
| `uploads[].checking` true or false | Whether the server is reading the whole file now, to check it. |
| `uploads[].filename` text, or null | The file’s name, shown to people. |
| `uploads[].file_name` text, or null | The same as `filename`, under its older name. |
| `uploads[].length` number | The whole file’s size in bytes. |
| `uploads[].offset` number | How many bytes have arrived. |
| `uploads[].media_item_id` text, or null | The message it is a recording of. |
| `uploads[].created_at` time | When it was started. |
| `uploads[].expires_at` time | When it expires unless more bytes arrive. |
| `uploads[].started_by` object, or null | Who started it. `null` when that is not known. |
| `uploads[].started_by.id` text | The person’s id. |
| `uploads[].started_by.name` text, or null | The person’s name. |
| `uploads[].error` text, or null | Why it failed. |
| `uploads[].asset` object, or null | The recording it became. `null` until it is complete. |
| `uploads[].asset.id` text | The recording’s id. |
| `uploads[].asset.state` text | How far processing is. Also `receiving`, `received`, `probing`, `ready`, `failed`, `deleted`. |
| `uploads[].asset.error` text, or null | Why processing failed. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), or their role allows it only after a second step (`second_step_required`). |
| `404 not_found`  | There is no such church. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -G "https://watch.harborlight.example/api/v1/churches/harbor-light/uploads" \
  --data-urlencode "media_item_id=carols-east" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/uploads",
  "https://watch.harborlight.example"
);
url.searchParams.set("media_item_id", "carols-east");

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
url.path = "/api/v1/churches/harbor-light/uploads"
url.queryItems = [
  .init(name: "media_item_id", value: "carols-east"),
]

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "uploads": [
    {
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

500:

```
{
  "error": {
    "code": "internal",
    "message": "Something went wrong on the server."
  }
}
```
