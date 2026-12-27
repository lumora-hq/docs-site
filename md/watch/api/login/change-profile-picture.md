# Change profile picture

Keeps the profile picture the person chose, on every device they use. The colour behind it comes with the picture.

`PATCH /api/v1/churches/{church}/me`

Needs a login

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `avatar` text, required | The picture’s name. One of `dove`, `harp`, `rainbow`, `ark`, `grapes`, `tree`, `lamp`, `fish`, `crown`, `anchor`, `lamb`, `scroll`. |

## Response

`200`. The account, with the new picture.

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
| `400 bad_request`  | `avatar` is missing or is not one of the twelve pictures, and nothing changed. A body that is not valid JSON gets plain text. |
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |
| `415`  | The body was not sent as `application/json`. The answer is plain text. |
| `422`  | The body is JSON, but not an object. The answer is plain text. |

cURL:

```
curl -X PATCH "https://watch.harborlight.example/api/v1/churches/harbor-light/me" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "avatar": "dove"
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PATCH",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "avatar": "dove"
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/me"

var request = URLRequest(url: url.url!)
request.httpMethod = "PATCH"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "avatar": "dove"
}
"""#.utf8)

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
  "avatar": "dove",
  "color": "#164a72",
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

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "A picture is one of these: dove, harp, rainbow, ark, grapes, tree, lamp, fish, crown, anchor, lamb, scroll."
  }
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

415:

```
Expected request with `Content-Type: application/json`
```

422:

```
Failed to deserialize the JSON body into the target type: invalid type: string "dove", expected struct Changes at line 1 column 6
```
