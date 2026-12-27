# Update AI settings

Sets the church’s AI settings, whole. A feature you leave out is turned off.

`PUT /api/v1/churches/{church}/admin/ai`

Needs a login · Owner · Administrator

**Recordings from before.** Turning transcripts on covers recordings processed from then on. Ask for an older one with `POST …/admin/media/{id}/transcribe`.

**Turning a feature off.** Work that was asked for and has not run yet is cancelled.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `transcripts` object | Transcribe each recording once it is processed. |
| `transcripts.enabled` true or false | Whether it is on. It is `false` if you leave it out. |
| `transcripts.language` text, or null | The language spoken, such as `en`. `null` or `auto` to have it detected. |
| `chapters` object | Draft the parts of a service. Needs transcripts. |
| `chapters.enabled` true or false | Whether it is on. Off if left out. |
| `details` object | Draft a title, description, scripture and speaker. Needs transcripts. |
| `details.enabled` true or false | Whether it is on. Off if left out. |
| `summaries` object | Draft a summary and questions. Needs transcripts. |
| `summaries.enabled` true or false | Whether it is on. Off if left out. |
| `translations` object | Draft captions in other languages. Needs transcripts. |
| `translations.enabled` true or false | Whether it is on. It is `false` if you leave it out. |
| `translations.languages` list of text | The languages, as tags such as `es` or `pt-BR`. At least one when this is on. |
| `clips` object | Suggest moments to share. Needs transcripts. |
| `clips.enabled` true or false | Whether it is on. Off if left out. |
| `posters` object | Pick a frame to stand for each recording. |
| `posters.enabled` true or false | Whether it is on. Off if left out. |
| `search` object | Let viewers search approved transcripts by topic. |
| `search.enabled` true or false | Whether it is on. Off if left out. |
| `related` object | Show viewers messages like the one they watch. |
| `related.enabled` true or false | Whether it is on. Off if left out. |

## Response

`200`. The settings, as kept.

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
| `400 bad_request`  | A language is not a language tag, there are more than 8, translations are on with no language, or a feature that needs transcripts is on without them. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/ai" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "transcripts": {
    "enabled": true,
    "language": "en"
  },
  "chapters": {
    "enabled": true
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
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/ai",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "transcripts": {
      "enabled": true,
      "language": "en"
    },
    "chapters": {
      "enabled": true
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
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/ai"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "transcripts": {
    "enabled": true,
    "language": "en"
  },
  "chapters": {
    "enabled": true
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
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "transcripts": {
    "enabled": true,
    "language": "en"
  },
  "chapters": {
    "enabled": true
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

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "“chapters” is made from transcripts: turn transcripts on too."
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
    "message": "This needs one of these roles at the church: owner, administrator."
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
Failed to deserialize the JSON body into the target type: transcripts.enabled: invalid type: string "yes", expected a boolean at line 1 column 33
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
