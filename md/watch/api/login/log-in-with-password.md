# Log in with password

Gives a token for an email address and a password, for a church’s own tools. Someone with a staff role counts as a viewer until they pass a second step, which they can do here with `code`.

`POST /api/v1/churches/{church}/sign-in`

No login needed

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |

### Body

Form-encoded.

| Field | What it is |
|---|---|
| `email` text, required | The account’s email address. |
| `password` text, required | The account’s password. |
| `client` text | What the token is for, as the person sees it in their list of logins. Up to 80 characters are kept. It is `Login` if you leave it out. |
| `code` text | A one-time code or a recovery code, to pass a second step at once. |

## Response

`200`. The person is logged in. The token lasts 180 days.

| Field | What it is |
|---|---|
| `access_token` text | The token to send as `Authorization: Bearer`. It is given once, so keep it safe. |
| `token_type` text | Always `Bearer`. |
| `expires_in` number | How many seconds the token lasts. |
| `staff_until` time, or null | Until when the person’s staff roles count. It is `null` when no `code` was sent. |
| `account` object | The person who logged in. |
| `account.id` text | The person’s id. |
| `account.name` text | The name to show. |
| `account.full_name` text, or null | Their full name, if it is known. |
| `account.kind` text | Always `member`. |
| `account.avatar` text | Their profile picture’s name. One of `dove`, `harp`, `rainbow`, `ark`, `grapes`, `tree`, `lamp`, `fish`, `crown`, `anchor`, `lamb`, `scroll`. |
| `account.color` text | The colour behind the picture, which comes with it. As `#rrggbb`. |
| `account.home_campus` text, or null | Their home campus. |
| `account.my_list` list of text | What they put on their list, newest first, as keys such as `series:advent`. |
| `account.captions` object | How they like captions. Left out when they have not said. |
| `account.captions.on` true or false | Whether captions are shown. |
| `account.captions.language` text | The language’s code. |
| `account.captions.style` text | The text’s style, such as `large`. |
| `account.captions.background` text | What is behind the text, such as `dim`. |
| `account.autoplay` true or false | Whether the next message starts by itself. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | The email address and password do not match an account. |
| `403 passwords_off`  | No token was given, and `code` says why. `forbidden`: the account is not a member of the church. `passwords_off`: the church does not log people in with passwords. `second_step_refused`: the one-time or recovery code is not right. |
| `404 not_found`  | There is no church with this id. |
| `415`  | The body was not sent as `application/x-www-form-urlencoded`. The answer is plain text. |
| `422`  | A required field is missing. The answer is plain text. |
| `429 too_many_requests`  | There were more than 20 tries from your address or 10 for this email address in five minutes, or too many wrong one-time codes. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/sign-in" \
  --data-urlencode "email=ruth@harborlight.example" \
  --data-urlencode "password=…" \
  --data-urlencode "client=Schedule tool" \
  --data-urlencode "code=123 456"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/sign-in",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  body: new URLSearchParams({
    "email": "ruth@harborlight.example",
    "password": "…",
    "client": "Schedule tool",
    "code": "123 456"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/sign-in"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("application/x-www-form-urlencoded", forHTTPHeaderField: "Content-Type")
request.httpBody = Data("email=ruth%40harborlight.example&password=%E2%80%A6&client=Schedule+tool&code=123+456".utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "access_token": "lw_at_…",
  "token_type": "Bearer",
  "expires_in": 15552000,
  "staff_until": "2026-12-27T02:10:00Z",
  "account": {
    "id": "ruth",
    "name": "Ruth",
    "full_name": "Ruth Alvarez",
    "kind": "member",
    "avatar": "grapes",
    "color": "#65204c",
    "home_campus": "downtown",
    "my_list": [
      "series:rooted",
      "message:psalm-121"
    ],
    "captions": {
      "on": true,
      "language": "en",
      "style": "large",
      "background": "dim"
    },
    "autoplay": true
  }
}
```

401:

```
{
  "error": {
    "code": "unauthorized",
    "message": "That email and password don't match an account."
  }
}
```

403:

```
{
  "error": {
    "code": "passwords_off",
    "message": "Harbor Light Church logs in with its own provider: use token exchange."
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

415:

```
Form requests must have `Content-Type: application/x-www-form-urlencoded`
```

422:

```
Failed to deserialize form body: missing field `password`
```

429:

```
{
  "error": {
    "code": "too_many_requests",
    "message": "Too many attempts. Wait a little and try again."
  }
}
```
