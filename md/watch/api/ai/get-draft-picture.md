# Get a draft picture

Returns one of the frames a poster draft offers. The draft gives its address as `picture_uri`. The pictures are removed once someone decides.

`GET /api/v1/churches/{church}/admin/media/{id}/drafts/{draft}/pictures/{at_ms}.jpg`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `draft` in the path, required | The draft’s id. |
| `at_ms` in the path, required | The candidate’s `at_ms`. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The picture. It is `image/jpeg`.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `private, no-store`. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), or their role allows it only after a second step (`second_step_required`). |
| `404 not_found`  | There is no such church, message or draft, or it has no such picture. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/pictures/818120.jpg" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/pictures/818120.jpg",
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
url.path = "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/pictures/818120.jpg"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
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
    "message": "This draft has no such picture."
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
