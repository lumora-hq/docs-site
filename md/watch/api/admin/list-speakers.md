# List speakers

Lists the church’s speakers by name, with how many messages and services name each.

`GET /api/v1/churches/{church}/admin/speakers`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The speakers.

| Field | What it is |
|---|---|
| `speakers` list | The speakers. |
| `speakers[].id` text | The speaker’s id. |
| `speakers[].name` text | Their name. |
| `speakers[].role` text, or null | What they do, such as “Teaching Pastor”. |
| `speakers[].campus_id` text, or null | Their campus. |
| `speakers[].bio` text, or null | A few words about them. |
| `speakers[].media_items` number | How many messages name them, not counting deleted ones. |
| `speakers[].live_events` number | How many services they speak at or host. |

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
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/speakers" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/speakers",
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
url.path = "/api/v1/churches/harbor-light/admin/speakers"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "speakers": [
    {
      "id": "marcus",
      "name": "Marcus Lee",
      "role": "Teaching Pastor",
      "campus_id": "downtown",
      "bio": null,
      "media_items": 2,
      "live_events": 1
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
