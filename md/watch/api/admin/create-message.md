# Create a message

Makes a new message as a draft. Its recording comes from an upload that names it in `media_item_id`.

`POST /api/v1/churches/{church}/admin/media`

Needs a login · Owner · Administrator · Media manager

**Limited to campuses.** Someone whose role is for some campuses must name theirs in `campus_ids`, and no other.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `id` text | The id to give it: letters, digits, `-` and `_`. One is made if left out. Not `live`, `artwork` or `uploads`. |
| `title` text, required | Its title. |
| `description` text, or null | Its description. |
| `synopsis` text, or null | One short line about it. |
| `series_id` text, or null | The series it is in. |
| `part` text, or null | Its place in the series, such as “Week 3”. |
| `position` number | Its place among the messages of its series. Lower comes first. |
| `speaker_id` text, or null | Who speaks. |
| `scripture` text, or null | The scripture it is on. |
| `audience` text | Who it is for. One of `everyone`, `family`. |
| `visibility` text | Who may watch it once it is published. `unlisted` plays for anyone with its id. Also `public`, `members`. |
| `campus_ids` list of text | The campuses it belongs to, set whole. Empty for the whole church. |
| `artwork` object | Its pictures, set whole. Each is a key of the church’s own artwork. |
| `artwork.tile` text | The picture in lists. |
| `artwork.backdrop` text | The wide picture behind its page. |

## Response

`201`. The message was made.

| Field | What it is |
|---|---|
| `id` text | The message’s id. |
| `publish_state` text | Its state now. One of `draft`, `in_review`, `scheduled`, `published`, `unpublished`. |
| `version` number | Its version now. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The title is missing or blank, the id is not allowed, or a series, speaker or campus is not the church’s or is a retired campus. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church. |
| `409 conflict`  | The id is taken (`conflict`). |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "id": "advent-3",
  "title": "Joy in the Wilderness",
  "series_id": "advent",
  "part": "Week 3",
  "speaker_id": "marcus",
  "scripture": "Isaiah 35",
  "audience": "family",
  "visibility": "public",
  "campus_ids": [
    "downtown"
  ],
  "artwork": {
    "tile": "harbor-light/artwork/advent-3.tile.jpg"
  }
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "id": "advent-3",
    "title": "Joy in the Wilderness",
    "series_id": "advent",
    "part": "Week 3",
    "speaker_id": "marcus",
    "scripture": "Isaiah 35",
    "audience": "family",
    "visibility": "public",
    "campus_ids": [
      "downtown"
    ],
    "artwork": {
      "tile": "harbor-light/artwork/advent-3.tile.jpg"
    }
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "id": "advent-3",
  "title": "Joy in the Wilderness",
  "series_id": "advent",
  "part": "Week 3",
  "speaker_id": "marcus",
  "scripture": "Isaiah 35",
  "audience": "family",
  "visibility": "public",
  "campus_ids": [
    "downtown"
  ],
  "artwork": {
    "tile": "harbor-light/artwork/advent-3.tile.jpg"
  }
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

201:

```
{
  "id": "advent-3",
  "publish_state": "draft",
  "version": 2
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "A media item needs a title."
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
    "message": "A media item with that id exists."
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
