# Create a series

Adds a series. The apps show it once a message in it is listed.

`POST /api/v1/churches/{church}/admin/series`

Needs a login · Owner · Administrator · Media manager

**Putting messages in it.** Set `series_id` on each message.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `id` text | The id to give it: letters, digits, `-` and `_`. One is made if left out. Not `live`, `artwork`, `uploads` or `order`. |
| `title` text, required | Its title. |
| `kicker` text, or null | A short line over the title. |
| `kind` text | What it holds. One of `messages`, `study`, `worship`. It is `messages` if you leave it out. |
| `scripture` text, or null | The scripture it is on. |
| `subtitle` text, or null | A line under the title. |
| `description` text, or null | Its description. |
| `color` text, or null | A color, as `#` and six hexadecimal digits. |
| `artwork` object | Its pictures, set whole. Each is a key of the church’s own artwork or a full URL. `{}` for none. |
| `artwork.poster` text | The poster picture. |
| `artwork.tile` text | The tile picture. |
| `artwork.title` text | The title picture. |
| `position` number | Its place in the list. Lower comes first. A new one goes last. |
| `message_count` number, or null | How many messages it has, when that is more than the library holds. |

## Response

`201`. The series was made.

| Field | What it is |
|---|---|
| `id` text | The series’ id. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The title is missing or blank, or the id, color, artwork or message count is not allowed. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church. |
| `409 conflict`  | The id is taken. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/series" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "id": "advent",
  "title": "Advent: Waiting Well",
  "kicker": "ADVENT",
  "kind": "messages",
  "color": "#1d2a6b",
  "artwork": {
    "poster": "harbor-light/artwork/advent.poster.jpg"
  }
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/series",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "id": "advent",
    "title": "Advent: Waiting Well",
    "kicker": "ADVENT",
    "kind": "messages",
    "color": "#1d2a6b",
    "artwork": {
      "poster": "harbor-light/artwork/advent.poster.jpg"
    }
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/series"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "id": "advent",
  "title": "Advent: Waiting Well",
  "kicker": "ADVENT",
  "kind": "messages",
  "color": "#1d2a6b",
  "artwork": {
    "poster": "harbor-light/artwork/advent.poster.jpg"
  }
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

201:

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
    "message": "No such church."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "A series with that id exists."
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
