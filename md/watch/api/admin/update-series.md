# Update a series

Changes the fields you send and leaves the rest. The apps show the change on their next read.

`PATCH /api/v1/churches/{church}/admin/series/{id}`

Needs a login · Owner · Administrator · Media manager

**Taking a field away.** Send `null`, or only spaces, to take an optional field away. The name or title can be changed, not taken away. An `id` is ignored.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The series’ id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `title` text | Its title. |
| `kicker` text, or null | A short line over the title. |
| `kind` text | What it holds. One of `messages`, `study`, `worship`. |
| `scripture` text, or null | The scripture it is on. |
| `subtitle` text, or null | A line under the title. |
| `description` text, or null | Its description. |
| `color` text, or null | A color, as `#` and six hexadecimal digits. |
| `artwork` object | Its pictures, set whole. Each is a key of the church’s own artwork or a full URL. `{}` for none. |
| `artwork.poster` text | The poster picture. |
| `artwork.tile` text | The tile picture. |
| `artwork.title` text | The title picture. |
| `position` number | Its place in the list. Lower comes first. |
| `message_count` number, or null | How many messages it has, when that is more than the library holds. |

## Response

`200`. The series was changed.

| Field | What it is |
|---|---|
| `id` text | The series’ id. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The title is blank, or the color, artwork or message count is not allowed. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or series. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PATCH "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/series/advent" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "subtitle": "4 messages · 2026",
  "color": "#1d2a6b"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/series/advent",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PATCH",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "subtitle": "4 messages · 2026",
    "color": "#1d2a6b"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/series/advent"

var request = URLRequest(url: url.url!)
request.httpMethod = "PATCH"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "subtitle": "4 messages · 2026",
  "color": "#1d2a6b"
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "advent"
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "A color is # and six hexadecimal digits: #1d2a6b."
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
    "message": "No such series."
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
Failed to deserialize the JSON body into the target type: title: invalid type: integer `3`, expected a string at line 1 column 11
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
