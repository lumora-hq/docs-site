# Update a message

Changes the fields you send and leaves the rest. It does not publish anything, but changes to a published message are seen at once.

`PATCH /api/v1/churches/{church}/admin/media/{id}`

Needs a login · Owner · Administrator · Media manager

**Taking a field away.** Send `null`, or only spaces, for `synopsis`, `description`, `series_id`, `part`, `speaker_id` or `scripture`. For any other field, `null` changes nothing.

**Two people at once.** Send the `version` you read as `expected_version`. If someone has changed the message since, the answer is `409` with `version_moved` and nothing is written. Left out, there is no check.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `title` text | Its title. It can be changed, not taken away. |
| `description` text, or null | Its description. `null` takes it away. |
| `synopsis` text, or null | One short line about it. `null` takes it away. |
| `series_id` text, or null | The series it is in. `null` takes it away. |
| `part` text, or null | Its place in the series, such as “Week 3”. `null` takes it away. |
| `position` number | Its place among the messages of its series. Lower comes first. |
| `speaker_id` text, or null | Who speaks. `null` takes it away. |
| `scripture` text, or null | The scripture it is on. `null` takes it away. |
| `audience` text | Who it is for. One of `everyone`, `family`. |
| `visibility` text | Who may watch it once it is published. `unlisted` plays for anyone with its id. Also `public`, `members`. |
| `campus_ids` list of text | The campuses it belongs to, set whole. Empty for the whole church. |
| `artwork` object | Its pictures, set whole. Each is a key of the church’s own artwork. |
| `artwork.tile` text | The picture in lists. |
| `artwork.backdrop` text | The wide picture behind its page. |
| `expected_version` number | The `version` you read. If it has moved, nothing is written. |

## Response

`200`. The message was changed.

| Field | What it is |
|---|---|
| `id` text | The message’s id. |
| `version` number | Its version now. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The title is blank, or a series, speaker or campus is not the church’s or is a retired campus. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 version_moved`  | The message has changed since you read it (`version_moved`), or is deleted (`deleted`). |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PATCH "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "title": "Christmas Eve",
  "speaker_id": null,
  "expected_version": 4
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PATCH",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "title": "Christmas Eve",
    "speaker_id": null,
    "expected_version": 4
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve"

var request = URLRequest(url: url.url!)
request.httpMethod = "PATCH"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "title": "Christmas Eve",
  "speaker_id": null,
  "expected_version": 4
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "christmas-eve",
  "version": 5
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "A series, speaker or campus it names doesn't exist."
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
    "message": "No such media item."
  }
}
```

409:

```
{
  "error": {
    "code": "version_moved",
    "message": "Someone changed this while you were looking at it. Nothing was saved: read it again."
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
Failed to deserialize the JSON body into the target type: position: invalid type: string "three", expected i32 at line 1 column 20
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
