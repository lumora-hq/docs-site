# Transcribe a message

Asks for a transcription of a message’s recording now. Use it for a recording from before transcripts were on, or to do it again in another language.

`POST /api/v1/churches/{church}/admin/media/{id}/transcribe`

Needs a login · Owner · Administrator · Media manager

**Which recording.** If a recording is waiting to replace the current one, it is the one transcribed.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON. May be left out.

| Field | What it is |
|---|---|
| `language` text, or null | The language spoken, as a tag. The church’s setting if left out. |

## Response

`202`. It was asked for. The draft appears among the message’s drafts when the job is done.

| Field | What it is |
|---|---|
| `media_item_id` text | The message’s id. |
| `asset_id` text | The recording’s id. |
| `job_id` text | The job’s id. |
| `language` text, or null | The language you asked for. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | `language` is not a language tag. Also for a body that is not JSON or does not fit the fields. |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or message. |
| `409 conflict`  | Transcripts are off, or there is no recording or it is still being processed (`conflict`), or the message is deleted (`deleted`). |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/transcribe" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "language": "es"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/transcribe",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "language": "es"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/transcribe"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "language": "es"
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
  "job_id": "01a2861c-325c-7b1e-8f42-6d0a93c5e718",
  "language": "es"
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "“spanish” is not a language tag."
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
    "message": "Transcripts are off for this church: turn them on in its AI settings first."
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
