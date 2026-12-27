# Order series

Sets the order the apps list series in. Name every series of the church once.

`PUT /api/v1/churches/{church}/admin/series/order`

Needs a login · Owner · Administrator · Media manager

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `order` list of text, required | Every series’ id, in order. |

## Response

`200`. The order is set.

| Field | What it is |
|---|---|
| `order` list of text | The ids, in order. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The order leaves one out, or names one twice or one that is not there. The message says what there is now. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/series/order" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "order": [
    "advent",
    "rooted",
    "acts"
  ]
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/series/order",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "order": [
      "advent",
      "rooted",
      "acts"
    ]
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/series/order"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "order": [
    "advent",
    "rooted",
    "acts"
  ]
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "order": [
    "advent",
    "rooted",
    "acts"
  ]
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "The order names every one of the church's series once. They are now: acts, advent, rooted."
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
    "message": "No such church."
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
Failed to deserialize the JSON body into the target type: missing field `order` at line 1 column 2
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
