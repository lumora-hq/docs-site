# Unassign an AI task

Has a task done on the church’s own server again. It is not an error if it already was.

`DELETE /api/v1/churches/{church}/admin/ai/tasks/{task}`

Needs a login · Owner · Administrator

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `task` in the path, required | The AI task. One of `transcripts`, `chapters`, `details`, `summaries`, `translations`, `clips`, `posters`, `search`. |
| `Authorization` header, required | `Bearer` and an access token. |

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
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church or task. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X DELETE "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/ai/tasks/transcripts" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/ai/tasks/transcripts",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "DELETE",
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/ai/tasks/transcripts"

var request = URLRequest(url: url.url!)
request.httpMethod = "DELETE"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "task": "transcripts",
  "done_by": "this_server"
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
    "message": "There is no AI task “subtitles”: they are transcripts, chapters, details, summaries, translations, clips, posters, search."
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
