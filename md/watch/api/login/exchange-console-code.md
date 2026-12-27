# Exchange a console code

Gives the web console’s server a token for the code a browser came back with. It is for the console only, and it is there only on a server that has a console set up.

`POST /api/v1/console/token`

No login needed

**One try.** A code works once, for 60 seconds. A wrong verifier uses it up.

## Request

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `code` text, required | The code the browser came back with. |
| `verifier` text, required | The PKCE verifier whose hash was sent as `challenge`. |

## Response

`200`. Who logged in, and where they work. When no church was named and there is not exactly one, or the named one is not in the list, there is no token.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `no-store`: the answer holds a secret. |
| `person` object | Who logged in. |
| `person.id` text | The person’s id. |
| `person.name` text | The person’s name. |
| `churches` list | The churches where the person has a role above a viewer’s, in order of name. |
| `churches[].id` text | The church’s id. |
| `churches[].name` text | The church’s name. |
| `churches[].roles` list of text | The person’s roles there. One of `owner`, `administrator`, `media_manager`, `producer`, `operator`, `publisher`, `viewer`. |
| `church_id` text, or null | The church the token is for. |
| `token` text, or null | The access token. |
| `expires_in` number, or null | How many seconds the token lasts. |
| `staff_until` time, or null | Until when the person’s staff roles count. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 code_refused`  | The code was used, is late or unknown, came with a wrong verifier, or its person has logged out since. A body that is not valid JSON gets plain text. |
| `404`  | The server has no web console set up. There is no body. |
| `415`  | The body was not sent as `application/json`. The answer is plain text. |
| `422`  | The body is JSON, but a field is missing or has the wrong type. The answer is plain text. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/console/token" \
  -H "Content-Type: application/json" \
  -d '{
  "code": "lw_cc_…",
  "verifier": "…"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/console/token",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "code": "lw_cc_…",
    "verifier": "…"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/console/token"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "code": "lw_cc_…",
  "verifier": "…"
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "person": {
    "id": "ruth",
    "name": "Ruth"
  },
  "churches": [
    {
      "id": "grace-chapel",
      "name": "Grace Chapel",
      "roles": [
        "producer"
      ]
    },
    {
      "id": "harbor-light",
      "name": "Harbor Light",
      "roles": [
        "owner",
        "viewer"
      ]
    }
  ],
  "church_id": "harbor-light",
  "token": "lw_at_…",
  "expires_in": 43200,
  "staff_until": "2026-12-27T02:10:00Z"
}
```

400:

```
{
  "error": {
    "code": "code_refused",
    "message": "That code gives nothing: it was used, has run out, or isn't yours. Send the person to log in again."
  }
}
```

415:

```
Expected request with `Content-Type: application/json`
```

422:

```
Failed to deserialize the JSON body into the target type: missing field `verifier` at line 1 column 12
```
