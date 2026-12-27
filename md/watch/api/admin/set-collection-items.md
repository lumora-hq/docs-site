# Set collection items

Makes a collection hold exactly what you send, in that order. Use it to reorder a collection, or to add and take out several things at once.

`PUT /api/v1/churches/{church}/admin/collections/{id}/items`

Needs a login · Owner · Administrator · Media manager

**Unpublished messages.** A message that is not listed yet can be in a collection. The apps show it there once it is.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The collection’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `items` list, required | All it is to hold, in order. |
| `items[].kind` text, required | What it is. One of `media_item`, `series`, `live_event`. |
| `items[].id` text, required | Its id. |

## Response

`200`. The collection holds these.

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
| `400 bad_request`  | One names nothing the church has, is there twice, or is a deleted message the collection did not hold. Nothing changes. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or collection. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/collections/advent-christmas/items" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "items": [
    {
      "kind": "series",
      "id": "advent"
    },
    {
      "kind": "media_item",
      "id": "advent-1"
    }
  ]
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/collections/advent-christmas/items",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "items": [
      {
        "kind": "series",
        "id": "advent"
      },
      {
        "kind": "media_item",
        "id": "advent-1"
      }
    ]
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/collections/advent-christmas/items"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "items": [
    {
      "kind": "series",
      "id": "advent"
    },
    {
      "kind": "media_item",
      "id": "advent-1"
    }
  ]
}
"""#.utf8)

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
    },
    {
      "kind": "media_item",
      "id": "advent-1"
    }
  ]
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "There is no media_item advent-9."
  }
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
    "message": "No such collection."
  }
}
```

413:

```
Failed to buffer the request body: length limit exceeded
```

415:

```
Expected request with `Content-Type: application/json`
```

422:

```
Failed to deserialize the JSON body into the target type: missing field `items` at line 1 column 2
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
