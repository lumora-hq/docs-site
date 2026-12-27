# Exchange a token

Swaps a token from the church’s own login provider, such as Firebase, Supabase or Clerk, for a Lumora token. Use it when the church’s own app has logged the person in already.

`POST /api/v1/churches/{church}/token`

No login needed

**Errors here.** A `400` has `error` and `error_description` at the top level, as RFC 6749 says, not the usual error shape.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |

### Body

Form-encoded.

| Field | What it is |
|---|---|
| `grant_type` text, required | Always this value. |
| `subject_token` text, required | The provider’s token. |
| `subject_token_type` text, required | What kind of token it is. One of `urn:ietf:params:oauth:token-type:jwt`, `urn:ietf:params:oauth:token-type:id_token`. |
| `provider` text | Which of the church’s providers the token is from. Without it, the server goes by the issuer in the token. |
| `requested_token_type` text | The kind of token you want. Only this value is taken. |

## Response

`200`. The person is logged in. The token lasts 24 hours, and you can exchange again at any time.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `no-store`: the answer holds a secret. |
| `access_token` text | The token to send as `Authorization: Bearer`. It is given once, so keep it safe. |
| `token_type` text | Always `Bearer`. |
| `expires_in` number | How many seconds the token lasts. |
| `issued_token_type` text | Always `urn:ietf:params:oauth:token-type:access_token`. |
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
| `400 invalid_grant`  | No token was given, and `error` says why. `invalid_grant`: the token is not valid, is not from a provider the church has turned on, or the person may not log in. `confirm_account`: the address belongs to a staff account, whose owner must confirm in a browser first. `invalid_request`: `subject_token` is missing, or its type is wrong. `invalid_target`: you asked for another kind of token. `unsupported_grant_type`: `grant_type` is wrong. |
| `404 not_found`  | There is no church with this id. |
| `415`  | The body was not sent as `application/x-www-form-urlencoded`. The answer is plain text. |
| `429 too_many_requests`  | More than 60 requests came from your address in a minute. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/token" \
  --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
  --data-urlencode "subject_token=eyJhbGciOiJSUzI1NiIs…" \
  --data-urlencode "subject_token_type=urn:ietf:params:oauth:token-type:id_token"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/token",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  body: new URLSearchParams({
    "grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
    "subject_token": "eyJhbGciOiJSUzI1NiIs…",
    "subject_token_type": "urn:ietf:params:oauth:token-type:id_token"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/token"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("application/x-www-form-urlencoded", forHTTPHeaderField: "Content-Type")
request.httpBody = Data("grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Atoken-exchange&subject_token=eyJhbGciOiJSUzI1NiIs%E2%80%A6&subject_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aid_token".utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "access_token": "lw_at_…",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 86400,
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

400:

```
{
  "error": "invalid_grant",
  "error_description": "The token is not from a provider this church has turned on."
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

429:

```
{
  "error": {
    "code": "too_many_requests",
    "message": "Too many attempts. Wait a little and try again."
  }
}
```
