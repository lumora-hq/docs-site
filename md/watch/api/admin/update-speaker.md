# Update a speaker

Changes the fields you send and leaves the rest. The apps show the change on their next read.

`PATCH /api/v1/churches/{church}/admin/speakers/{id}`

Needs a login · Owner · Administrator · Media manager

**Taking a field away.** Send `null`, or only spaces, to take an optional field away. The name or title can be changed, not taken away. An `id` is ignored.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The speaker’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `name` text | Their name. |
| `role` text, or null | What they do, such as “Teaching Pastor”. |
| `campus_id` text, or null | Their campus. |
| `bio` text, or null | A few words about them. |

## Response

`200`. The speaker was changed.

| Field | What it is |
|---|---|
| `id` text | The speaker’s id. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The name is blank, or the campus is not the church’s or is retired. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or speaker. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PATCH "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/speakers/marcus" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "role": "Teaching Pastor",
  "campus_id": null
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/speakers/marcus",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PATCH",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "role": "Teaching Pastor",
    "campus_id": null
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/speakers/marcus"

var request = URLRequest(url: url.url!)
request.httpMethod = "PATCH"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "role": "Teaching Pastor",
  "campus_id": null
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "marcus"
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "“uptown” is not one of this church's campuses."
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
    "message": "No such speaker."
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
Failed to deserialize the JSON body into the target type: name: invalid type: integer `3`, expected a string at line 1 column 10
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
