# Get a church

Gives the church’s name and what its apps show of it, such as its colour. It also says whether you can search the church’s messages by topic.

`GET /api/v1/churches/{church}`

No login needed

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `If-None-Match` header | The `ETag` of the answer you have. When it is still current, you get `304` and no body. |

## Response

### 200

The church.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |
| `id` text | The church’s id. |
| `name` text | The church’s name. |
| `branding` object | What the church’s apps show. A church may have more or fewer fields than these. |
| `branding.short_name` text, or null | The name where there is little room. |
| `branding.lockup` list of text, or null | The name as it is set beside the logo, line by line. |
| `branding.brand_color` text, or null | The church’s colour, as `#rrggbb`. |
| `branding.credit` text, or null | The small credit line in the apps. |
| `branding.domain` text, or null | The church’s web domain. |
| `topic_search` true or false | Always `true` when it is there: the church has topic search on, and messages to search. Otherwise the field is left out. |

### 304

Nothing changed since the answer whose tag you sent. There is no body.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `404 not_found`  | There is no church with this id. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light",
  "https://watch.harborlight.example"
);

const answer = await fetch(url);
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light"

var request = URLRequest(url: url.url!)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "harbor-light",
  "name": "Harbor Light Church",
  "branding": {
    "short_name": "Harbor Light",
    "lockup": [
      "Harbor Light",
      "Church"
    ],
    "brand_color": "#1b2a4a",
    "credit": "Built on Lumora",
    "domain": "harborlight.example"
  },
  "topic_search": true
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
