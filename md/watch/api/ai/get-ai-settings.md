# Get AI settings

Returns which AI features the church has on. Every feature is off until the church turns it on.

`GET /api/v1/churches/{church}/admin/ai`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The settings.

| Field | What it is |
|---|---|
| `transcripts` object | Transcribe each recording once it is processed. |
| `transcripts.enabled` true or false | Whether it is on. |
| `transcripts.language` text, or null | The language spoken, such as `en`. `null` to have it detected. |
| `chapters` object | Draft the parts of a service. |
| `chapters.enabled` true or false | Whether it is on. |
| `details` object | Draft a title, description, scripture and speaker. |
| `details.enabled` true or false | Whether it is on. |
| `summaries` object | Draft a summary and questions, once the transcript is approved. |
| `summaries.enabled` true or false | Whether it is on. |
| `translations` object | Draft captions in other languages, once the transcript is approved. |
| `translations.enabled` true or false | Whether it is on. |
| `translations.languages` list of text | The languages, as tags such as `es` or `pt-BR`. At most 8. |
| `clips` object | Suggest moments to share, once the transcript is approved. |
| `clips.enabled` true or false | Whether it is on. |
| `posters` object | Pick a frame to stand for each recording. |
| `posters.enabled` true or false | Whether it is on. |
| `search` object | Let viewers search approved transcripts by topic. |
| `search.enabled` true or false | Whether it is on. |
| `related` object | Show viewers messages like the one they watch. |
| `related.enabled` true or false | Whether it is on. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), or their role allows it only after a second step (`second_step_required`). |
| `404 not_found`  | There is no such church. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/ai" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/ai",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/ai"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "transcripts": {
    "enabled": false,
    "language": null
  },
  "chapters": {
    "enabled": false
  },
  "details": {
    "enabled": false
  },
  "summaries": {
    "enabled": false
  },
  "translations": {
    "enabled": false,
    "languages": []
  },
  "clips": {
    "enabled": false
  },
  "posters": {
    "enabled": false
  },
  "search": {
    "enabled": false
  },
  "related": {
    "enabled": false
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
    "message": "This needs one of these roles at the church: owner, administrator, media_manager, owner, administrator, publisher."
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

500:

```
{
  "error": {
    "code": "internal",
    "message": "Something went wrong on the server."
  }
}
```
