# Get a TV code

Starts logging in on a TV. Show the person `user_code`, and a QR code of `verification_uri_complete`, so they can log in on their phone.

`POST /api/v1/churches/{church}/device/code`

No login needed

**Order of steps.** Ask for a code, show it on the TV, then ask for the token every `interval` seconds until someone has logged in on their phone.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |

### Body

Form-encoded.

| Field | What it is |
|---|---|
| `client_id` text | What is asking. Send `lumora-watch-tv` on a TV. Another name is kept as the device’s name, up to 80 characters. It is `lumora-watch-tv` if you leave it out. |

## Response

`200`. A new code.

| Field | What it is |
|---|---|
| `Cache-Control` header | Always `no-store`: the answer holds a secret. |
| `device_code` text | The TV’s own secret, to ask for the token with. Never show it. |
| `user_code` text | The code to show on the TV. |
| `verification_uri` text | The page to open on a phone. |
| `verification_uri_complete` text | The same page with the code filled in, for a QR code. |
| `expires_in` number | How many seconds the code lasts. |
| `interval` number | How many seconds to wait between two requests for the token. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `404 not_found`  | There is no church with this id. |
| `415`  | The body was not sent as `application/x-www-form-urlencoded`. The answer is plain text. |
| `429 too_many_requests`  | More than 30 codes were asked for from your address in ten minutes. |

cURL:

```
curl -X POST "https://watch.harborlight.example/api/v1/churches/harbor-light/device/code" \
  --data-urlencode "client_id=lumora-watch-tv"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/device/code",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "POST",
  body: new URLSearchParams({
    "client_id": "lumora-watch-tv"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/device/code"

var request = URLRequest(url: url.url!)
request.httpMethod = "POST"
request.setValue("application/x-www-form-urlencoded", forHTTPHeaderField: "Content-Type")
request.httpBody = Data("client_id=lumora-watch-tv".utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "device_code": "lw_dc_…",
  "user_code": "K7Q-4MP",
  "verification_uri": "http://127.0.0.1:8481/tv",
  "verification_uri_complete": "http://127.0.0.1:8481/tv?code=K7Q4MP",
  "expires_in": 600,
  "interval": 5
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
