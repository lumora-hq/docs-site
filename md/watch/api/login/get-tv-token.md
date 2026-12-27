# Get a TV’s token

Asks whether someone has used the TV’s code. Until then the answer is `400` with `authorization_pending`. Once they have logged in, it gives the TV its token, one time only.

`POST /api/v1/churches/{church}/device/token`

No login needed

**How often to ask.** Ask every `interval` seconds, which is 5. If you get `slow_down`, wait longer before you ask again.

**Errors here.** A `400` has `error` and `error_description` at the top level, as RFC 8628 says, not the usual error shape.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |

### Body

Form-encoded.

| Field | What it is |
|---|---|
| `grant_type` text, required | Always this value. |
| `device_code` text, required | The `device_code` the TV was given. |
| `client_id` text | What is asking, as when the code was asked for. The server does not check it. |

## Response

`200`. Someone logged in, and this is the TV’s token. It lasts 180 days.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `no-store`: the answer holds a secret. |
| `access_token` text | The token to send as `Authorization: Bearer`. It is given once, so keep it safe. |
| `token_type` text | Always `Bearer`. |
| `expires_in` number | How many seconds the token lasts. |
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
| `400 authorization_pending`  | There is no token, and `error` says why. `authorization_pending`: nobody has used the code yet, so ask again. `slow_down`: you asked too soon, so wait longer. `expired_token`: get a new code. `access_denied`: the person said no. `invalid_grant`: the code is unknown or was used already. `invalid_request`: there is no `device_code`. `unsupported_grant_type`: `grant_type` is wrong. |
| `404 not_found`  | There is no church with this id. |
| `415`  | The body was not sent as `application/x-www-form-urlencoded`. The answer is plain text. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/device/token" \
  --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:device_code" \
  --data-urlencode "device_code=lw_dc_…" \
  --data-urlencode "client_id=lumora-watch-tv"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/device/token",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  body: new URLSearchParams({
    "grant_type": "urn:ietf:params:oauth:grant-type:device_code",
    "device_code": "lw_dc_…",
    "client_id": "lumora-watch-tv"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/device/token"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("application/x-www-form-urlencoded", forHTTPHeaderField: "Content-Type")
request.httpBody = Data("grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Adevice_code&device_code=lw_dc_%E2%80%A6&client_id=lumora-watch-tv".utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "access_token": "lw_at_…",
  "token_type": "Bearer",
  "expires_in": 15552000,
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
  "error": "authorization_pending",
  "error_description": "Nobody has used the code yet."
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
