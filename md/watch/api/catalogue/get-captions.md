# Get captions

Gives one caption track of a message as a whole WebVTT file, for reading. A player does not need it, because the stream has its own captions. A message for members only needs a member’s token.

`GET /api/v1/churches/{church}/media/{id}/captions/{language}.vtt`

Login optional

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `language` in the path, required | The track’s language, as in the message’s `captions`. |
| `Authorization` header | `Bearer` and an access token. |

## Response

`200`. The words, as a WebVTT file. It is `text/vtt`.

| Field | What it is |
|---|---|
| `Cache-Control` header | `public, max-age=300`, or `private, max-age=300` when you sent a token. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | The message is for members only and no token was sent, or the token is not valid here. |
| `403 church_suspended`  | The church is suspended, and the message is for members only. Only someone logged in there is told. |
| `404 not_found`  | There is no such church or message, or the message has no captions in this language. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/media/advent-3/captions/en.vtt"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/media/advent-3/captions/en.vtt",
  "https://watch.harborlight.example"
);

const answer = await fetch(url);
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/media/advent-3/captions/en.vtt"

var request = URLRequest(url: url.url!)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
WEBVTT

00:00:00.000 --> 00:00:03.600
DANA: Good morning,
and welcome to Harbor Light.
```

401:

```
{
  "error": {
    "code": "unauthorized",
    "message": "Log in as a member of the church to read this."
  }
}
```

403:

```
{
  "error": {
    "code": "church_suspended",
    "message": "This church is suspended. What it has published can still be watched, but nothing can be added, changed or published until it is turned on again."
  }
}
```

404:

```
{
  "error": {
    "code": "not_found",
    "message": "No captions in that language."
  }
}
```
