# Get preferences

Gives what the person keeps at this church: their home campus, their list, how they like captions, and autoplay.

`GET /api/v1/churches/{church}/me/preferences`

Needs a login

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The person’s preferences. Someone who has kept nothing gets the defaults.

| Field | What it is |
|---|---|
| `home_campus` text, or null | The id of their home campus. |
| `my_list` list of text | What they put on their list, newest first, as keys such as `series:advent`. |
| `captions` object or , or null | How they like captions. It is `null` when they have not said. |
| `autoplay` true or false | Whether the next message starts by itself. It is `true` unless they turned it off. |
| `history_cleared_at` time, or null | When they last cleared their watch history. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |
| `404 not_found`  | There is no church with this id. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/me/preferences" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me/preferences",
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
url.path = "/api/v1/churches/harbor-light/me/preferences"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "home_campus": "downtown",
  "my_list": [
    "series:rooted",
    "event:christmas-eve-5",
    "message:psalm-121"
  ],
  "captions": {
    "on": true,
    "language": "en",
    "style": "large",
    "background": "dim"
  },
  "autoplay": true,
  "history_cleared_at": null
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
