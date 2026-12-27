# List series

Lists the church’s series in the order the apps show them, whether or not anything in them is published.

`GET /api/v1/churches/{church}/admin/series`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The series.

| Field | What it is |
|---|---|
| `series` list | The series. |
| `series[].id` text | The series’ id. |
| `series[].title` text | Its title. |
| `series[].kicker` text, or null | A short line over the title. |
| `series[].kind` text | What it holds. One of `messages`, `study`, `worship`. |
| `series[].scripture` text, or null | The scripture it is on. |
| `series[].subtitle` text, or null | A line under the title. |
| `series[].description` text, or null | Its description. |
| `series[].color` text, or null | A color, as `#` and six hexadecimal digits. |
| `series[].artwork` object | Its pictures as they were given: each a key or a full URL. |
| `series[].artwork.poster` text | The poster picture. |
| `series[].artwork.tile` text | The tile picture. |
| `series[].artwork.title` text | The title picture. |
| `series[].position` number | Its place in the list. Lower comes first. |
| `series[].message_count` number, or null | How many messages the church says it has. |
| `series[].media_items` number | How many messages are in it, in any state but deleted. |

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
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/series" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/series",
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
url.path = "/api/v1/churches/harbor-light/admin/series"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "series": [
    {
      "id": "advent",
      "title": "Advent: Waiting Well",
      "kicker": "ADVENT",
      "kind": "messages",
      "scripture": "Isaiah, Luke",
      "subtitle": "4 messages · 2026",
      "description": null,
      "color": "#1d2a6b",
      "artwork": {
        "poster": "harbor-light/artwork/advent.poster.jpg"
      },
      "position": 0,
      "message_count": 4,
      "media_items": 4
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
