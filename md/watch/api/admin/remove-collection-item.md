# Remove a collection item

Takes one thing out of a collection. The thing itself stays.

`DELETE /api/v1/churches/{church}/admin/collections/{id}/items/{kind}/{item}`

Needs a login · Owner · Administrator · Media manager

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The collection’s id. |
| `kind` in the path, required | What it is. One of `media_item`, `series`, `live_event`. |
| `item` in the path, required | Its id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. It was taken out.

| Field | What it is |
|---|---|
| `id` text | The collection’s id. |
| `items` list | Its items, in order. |
| `items[].kind` text | What it is. One of `media_item`, `series`, `live_event`. |
| `items[].id` text | Its id. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or collection, or the collection does not hold it. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X DELETE "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/collections/advent-christmas/items/media_item/advent-1" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/collections/advent-christmas/items/media_item/advent-1",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "DELETE",
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/collections/advent-christmas/items/media_item/advent-1"

var request = URLRequest(url: url.url!)
request.httpMethod = "DELETE"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "advent-christmas",
  "items": [
    {
      "kind": "series",
      "id": "advent"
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
    "message": "It is not in the collection."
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
