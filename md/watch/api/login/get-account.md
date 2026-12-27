# Get your account

Gives the account of the person whose token you send, with what they keep at this church. `roles` has the roles that count now, which is only `viewer` until a second step is passed.

`GET /api/v1/churches/{church}/me`

Needs a login

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The person’s account.

| Field | What it is |
|---|---|
| `id` text | The person’s id. |
| `name` text | The name to show. |
| `full_name` text, or null | Their full name, if it is known. |
| `kind` text | Always `member`. |
| `avatar` text | Their profile picture’s name. One of `dove`, `harp`, `rainbow`, `ark`, `grapes`, `tree`, `lamp`, `fish`, `crown`, `anchor`, `lamb`, `scroll`. |
| `color` text | The colour behind the picture, which comes with it. As `#rrggbb`. |
| `home_campus` text, or null | Their home campus. |
| `my_list` list of text | What they put on their list, newest first, as keys such as `series:advent`. |
| `captions` object | How they like captions. Left out when they have not said. |
| `captions.on` true or false | Whether captions are shown. |
| `captions.language` text | The language’s code. |
| `captions.style` text | The text’s style, such as `large`. |
| `captions.background` text | What is behind the text, such as `dim`. |
| `autoplay` true or false | Whether the next message starts by itself. |
| `roles` list of text | The roles that count now. One of `owner`, `administrator`, `media_manager`, `producer`, `operator`, `publisher`, `viewer`. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/me" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me",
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
url.path = "/api/v1/churches/harbor-light/me"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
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
  "autoplay": true,
  "roles": [
    "viewer"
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
