# List watch progress

Gives where the person got to in each message, newest first, so they can go on watching on any device.

`GET /api/v1/churches/{church}/me/progress`

Needs a login

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The person’s progress.

| Field | What it is |
|---|---|
| `watch_progress` list | One entry for each message they watched. |
| `watch_progress[].media_item_id` text | The message’s id. |
| `watch_progress[].position_ms` number | Where they got to, in milliseconds. |
| `watch_progress[].completed` true or false | Whether they finished it. |
| `watch_progress[].updated_at` time | When it was last saved, by the server’s clock. |
| `watch_progress[].device` text | What they watched on. Empty when it is not known. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |
| `404 not_found`  | There is no church with this id. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/me/progress" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me/progress",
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
url.path = "/api/v1/churches/harbor-light/me/progress"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "watch_progress": [
    {
      "media_item_id": "advent-3",
      "position_ms": 1274000,
      "completed": false,
      "updated_at": "2026-12-17T15:00:00Z",
      "device": "Apple TV"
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

404:

```
{
  "error": {
    "code": "not_found",
    "message": "No such church."
  }
}
```
