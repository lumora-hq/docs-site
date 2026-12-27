# Get related messages

Returns what “More like this” is made from: the messages worked out as like this one, best first, and staff’s own choice.

`GET /api/v1/churches/{church}/admin/media/{id}/related`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The related messages.

| Field | What it is |
|---|---|
| `id` text | The message’s id. |
| `choice` list of text, or null | Staff’s own choice, in order. `null` when they made none. |
| `worked_out` list | What was worked out, whether or not each is listed now. |
| `worked_out[].media_item_id` text | The message’s id. |
| `worked_out[].title` text | Its title. |
| `worked_out[].score` number | How alike they are. Higher is more alike. |
| `worked_out[].scripture` text | The chapter of scripture both are on, if there is one. |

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
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/test-service/related" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/test-service/related",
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
url.path = "/api/v1/churches/harbor-light/admin/media/test-service/related"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "test-service",
  "choice": null,
  "worked_out": [
    {
      "media_item_id": "spurgeon-191-excerpt",
      "title": "Christ Glorified…",
      "score": 1.05,
      "scripture": "Zechariah 6"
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
