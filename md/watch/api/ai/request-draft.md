# Request a draft

Asks for something to be drafted from a message’s recording now. The draft appears among the message’s drafts when the job is done.

`POST /api/v1/churches/{church}/admin/media/{id}/{task}`

Needs a login · Owner · Administrator · Media manager

**What each needs.** `chapters` and `details` need a transcript, approved or drafted. `summaries`, `translations` and `clips` need an approved one. `posters` needs none.

**Chapters.** They are refused when the recording has chapters or a service order already.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `task` in the path, required | What to make. One of `chapters`, `details`, `summaries`, `translations`, `clips`, `posters`. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON. Only for `translations`. Ignored for the others.

| Field | What it is |
|---|---|
| `languages` list of text, or null | Which languages. All of the church’s if left out. |

## Response

`202`. It was asked for.

| Field | What it is |
|---|---|
| `media_item_id` text | The message’s id. |
| `asset_id` text | The recording’s id. |
| `job_id` text | The job’s id. Not for `translations`. |
| `job_ids` object | For `translations`: a job’s id for each language. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | For `translations`: a language is not a language tag, or there are more than 8. Also for a body that is not JSON or does not fit the fields. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 conflict`  | The feature is off, the recording is not ready, or what it needs is missing (`conflict`), or the message is deleted (`deleted`). |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/chapters" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "languages": [
    "fr"
  ]
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/chapters",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "languages": [
      "fr"
    ]
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/chapters"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "languages": [
    "fr"
  ]
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

202:

```
{
  "media_item_id": "spurgeon-191-excerpt",
  "asset_id": "01a2861b-faa8-7094-b403-1641f47478aa",
  "job_id": "01a2861c-325c-7b1e-8f42-6d0a93c5e718"
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "“french” is not a language tag, or one too many."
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
    "code": "conflict",
    "message": "This is made only from an approved transcript: approve its captions first."
  }
}
```

413:

```
Failed to buffer the request body: length limit exceeded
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
