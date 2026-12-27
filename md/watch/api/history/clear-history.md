# Clear watch history

Forgets everything the person watched at this church, on every device. `history_cleared_at` in their preferences then says when.

`DELETE /api/v1/churches/{church}/me/progress`

Needs a login

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`204`. The history is cleared.

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |
| `404 not_found`  | There is no church with this id. |

cURL:

```
curl -X DELETE "https://watch.harborlight.example/api/v1/churches/harbor-light/me/progress" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me/progress",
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
url.path = "/api/v1/churches/harbor-light/me/progress"

var request = URLRequest(url: url.url!)
request.httpMethod = "DELETE"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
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
