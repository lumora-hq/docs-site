# List AI services

Lists the church’s own AI services, as the server’s operator registered them, and what does each AI task.

`GET /api/v1/churches/{church}/admin/ai/services`

Needs a login · Owner · Administrator

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The services and tasks.

| Field | What it is |
|---|---|
| `services` list | The services. |
| `services[].id` text | The service’s id. |
| `services[].name` text | Its name. |
| `services[].kind` text | What it speaks. One of `openai_compatible`, `anthropic`. |
| `services[].host` text | The address it is at. |
| `services[].leaves_church` true or false | Whether what is sent leaves the church’s own network. |
| `services[].enabled` true or false | Whether it is on, on this server. |
| `services[].can` list of text | What it can do. One of `text_generation`, `image_input`, `embeddings`, `transcription`. |
| `tasks` list | Every AI task, and what does it. |
| `tasks[].task` text | The task. One of `transcripts`, `chapters`, `details`, `summaries`, `translations`, `clips`, `posters`, `search`. |
| `tasks[].done_by` text | The church’s own server, or a service. The fields below are there only for a service. Also `this_server`. |
| `tasks[].service` text | The service’s id. |
| `tasks[].name` text | The service’s name. |
| `tasks[].host` text | The address it is at. |
| `tasks[].leaves_church` true or false | Whether what is sent leaves the church’s own network. |
| `tasks[].model` text | The model, by the service’s own name for it. |
| `tasks[].agreed_by` text | The id of who agreed to it. |
| `tasks[].agreed_at` time | When they agreed. |
| `tasks[].problem` text, or null | Why its jobs fail. `null` when nothing is wrong. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), or their role is limited to some campuses (`campus_limited`). |
| `404 not_found`  | There is no such church. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/ai/services" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/ai/services",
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
url.path = "/api/v1/churches/harbor-light/admin/ai/services"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "services": [
    {
      "id": "openai",
      "name": "Our OpenAI account",
      "kind": "openai_compatible",
      "host": "api.openai.com",
      "leaves_church": true,
      "enabled": true,
      "can": [
        "text_generation",
        "image_input",
        "embeddings",
        "transcription"
      ]
    }
  ],
  "tasks": [
    {
      "task": "transcripts",
      "done_by": "this_server"
    },
    {
      "task": "chapters",
      "done_by": "this_server"
    },
    {
      "task": "details",
      "done_by": "this_server"
    },
    {
      "task": "summaries",
      "done_by": "this_server"
    },
    {
      "task": "translations",
      "done_by": "this_server"
    },
    {
      "task": "clips",
      "done_by": "this_server"
    },
    {
      "task": "posters",
      "done_by": "this_server"
    },
    {
      "task": "search",
      "done_by": "this_server"
    }
  ]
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

500:

```
{
  "error": {
    "code": "internal",
    "message": "Something went wrong on the server."
  }
}
```
