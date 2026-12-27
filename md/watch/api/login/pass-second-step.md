# Pass a second step

Makes the person’s staff roles count with the token they have, for some hours. A TV’s login can’t do this. The token stays good whatever the answer.

`POST /api/v1/churches/{church}/me/second-step`

Needs a login

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Form-encoded.

| Field | What it is |
|---|---|
| `code` text, required | A one-time code or a recovery code. Spaces and dashes do not matter. |

## Response

`200`. The second step was passed.

| Field | What it is |
|---|---|
| `staff_until` time | Until when the roles count. After that the token is a viewer’s again. |
| `roles` list of text | The roles that count now. One of `owner`, `administrator`, `media_manager`, `producer`, `operator`, `publisher`, `viewer`. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |
| `403 second_step_refused`  | The code is not right or was used before, or no second step counts for this login. Ask for another code, and keep the person logged in. |
| `415`  | The body was not sent as `application/x-www-form-urlencoded`. The answer is plain text. |
| `422`  | A required field is missing. The answer is plain text. |
| `429 too_many_requests`  | The account had 5 wrong one-time codes in 15 minutes or 20 in a day, or your address asked more than 60 times in five minutes. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/me/second-step" \
  -H "Authorization: Bearer lw_at_…" \
  --data-urlencode "code=123 456"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me/second-step",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  headers: {
    "Authorization": "Bearer lw_at_…",
  },
  body: new URLSearchParams({
    "code": "123 456"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/me/second-step"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/x-www-form-urlencoded", forHTTPHeaderField: "Content-Type")
request.httpBody = Data("code=123+456".utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "staff_until": "2026-12-27T02:10:00Z",
  "roles": [
    "owner"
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
    "code": "second_step_refused",
    "message": "That code isn’t right, or was used before. Wait for the next one and try it."
  }
}
```

415:

```
Form requests must have `Content-Type: application/x-www-form-urlencoded`
```

422:

```
Failed to deserialize form body: missing field `code`
```

429:

```
{
  "error": {
    "code": "too_many_requests",
    "message": "Too many wrong codes were given for this account. Wait 15 minutes and try again; after 20 in a day, wait until tomorrow."
  }
}
```
