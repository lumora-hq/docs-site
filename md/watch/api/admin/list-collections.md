# List collections

Lists the church’s collections in order, with all that each holds. That can be more than the apps show, which is only what is listed.

`GET /api/v1/churches/{church}/admin/collections`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The collections.

| Field | What it is |
|---|---|
| `collections` list | The collections. |
| `collections[].id` text | The collection’s id. |
| `collections[].title` text | Its title. |
| `collections[].subtitle` text, or null | A line under the title. |
| `collections[].description` text, or null | Its description. |
| `collections[].color` text, or null | A color, as `#` and six hexadecimal digits. |
| `collections[].artwork` object | Its pictures as they were given: each a key or a full URL. |
| `collections[].artwork.banner` text | The banner picture. |
| `collections[].artwork.tile` text | The tile picture. |
| `collections[].artwork.poster` text | The poster picture. |
| `collections[].position` number | Its place in the list. Lower comes first. |
| `collections[].items` list | All it holds, in order, whether or not the apps show it. |
| `collections[].items[].kind` text | What it is. One of `media_item`, `series`, `live_event`. |
| `collections[].items[].id` text | Its id. |
| `collections[].items[].title` text, or null | Its title. `null` when it is no longer there. |
| `collections[].items[].deleted` true or false | `true` for a deleted message. Left out otherwise. |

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
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/collections" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/collections",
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
url.path = "/api/v1/churches/harbor-light/admin/collections"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "collections": [
    {
      "id": "advent-christmas",
      "title": "Advent and Christmas",
      "subtitle": null,
      "description": null,
      "color": "#1d2a6b",
      "artwork": {},
      "position": 0,
      "items": [
        {
          "kind": "series",
          "id": "advent",
          "title": "Advent: Waiting Well"
        },
        {
          "kind": "media_item",
          "id": "advent-3",
          "title": "Joy in the Wilderness"
        }
      ]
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
