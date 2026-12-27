# Assign an AI task

Gives a task to a service from now on. Get the disclosure first, and send back its `agree`.

`PUT /api/v1/churches/{church}/admin/ai/tasks/{task}`

Needs a login · Owner · Administrator

**If the service fails.** The task is not done on the church’s own server instead. If the service’s address changes, its jobs fail until someone agrees again.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `task` in the path, required | The AI task. One of `transcripts`, `chapters`, `details`, `summaries`, `translations`, `clips`, `posters`, `search`. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `service` text, required | The service’s id. |
| `model` text, required | The model, by the service’s own name for it, in one word. |
| `agree` text, required | The disclosure’s `agree`, for the same service and model. |

## Response

`200`. The task, as it is now.

| Field | What it is |
|---|---|
| `task` text | The task. One of `transcripts`, `chapters`, `details`, `summaries`, `translations`, `clips`, `posters`, `search`. |
| `done_by` text | The church’s own server, or a service. The fields below are there only for a service. Also `this_server`. |
| `service` text | The service’s id. |
| `name` text | The service’s name. |
| `host` text | The address it is at. |
| `leaves_church` true or false | Whether what is sent leaves the church’s own network. |
| `model` text | The model, by the service’s own name for it. |
| `agreed_by` text | The id of who agreed to it. |
| `agreed_at` time | When they agreed. |
| `problem` text, or null | Why its jobs fail. `null` when nothing is wrong. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | The model is blank, too long or has spaces. The body is not JSON (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church, task or service. |
| `409 conflict`  | `agree` is missing or is for another model or address, or the service is turned off or cannot do the task. |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `415`  | The `Content-Type` is not `application/json`. Answered in plain text. |
| `422`  | The JSON does not fit the fields: a word where a number goes, a value that is not one of those listed, or a required field left out. Answered in plain text. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/ai/tasks/transcripts" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "service": "openai",
  "model": "whisper-1",
  "agree": "1c3be9d5a7f04e2286b1d90c5e7a34f8b2c60d1f9e85473a0cd6b7e1423f58a9"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/ai/tasks/transcripts",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "service": "openai",
    "model": "whisper-1",
    "agree": "1c3be9d5a7f04e2286b1d90c5e7a34f8b2c60d1f9e85473a0cd6b7e1423f58a9"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/ai/tasks/transcripts"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "service": "openai",
  "model": "whisper-1",
  "agree": "1c3be9d5a7f04e2286b1d90c5e7a34f8b2c60d1f9e85473a0cd6b7e1423f58a9"
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "task": "transcripts",
  "done_by": "service",
  "service": "openai",
  "name": "Our OpenAI account",
  "host": "api.openai.com",
  "leaves_church": true,
  "model": "whisper-1",
  "agreed_by": "u-ruth",
  "agreed_at": "2026-12-17T22:10:00Z",
  "problem": null
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "Name the model as the service does, in one word."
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
    "message": "This church has no such service: its server's operator registers them (lumora-admin ai-service add)."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "Read what this sends and where first: ask for the disclosure, and send back its “agree”."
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
Failed to deserialize the JSON body into the target type: missing field `service` at line 1 column 2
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
