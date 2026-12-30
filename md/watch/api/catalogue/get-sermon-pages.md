# Get sermon pages

Gives the preacher’s pages of a message, as the PDF the church added. They are there once the church has published them. A message for members only needs a member’s token.

`GET /api/v1/churches/{church}/media/{id}/sermon-pages/{pages}.pdf`

Login optional

**Take the address from the message.** Use the `uri` in the message’s `sermon_pages`. When other pages take the place of these, the address is another one.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `pages` in the path, required | The pages’ own id, as in the message’s `sermon_pages`. |
| `Authorization` header | `Bearer` and an access token. |

## Response

`200`. The pages. The file is as the church sent it, so leave alone any script or link in it. It is `application/pdf`.

| Field | What it is |
|---|---|
| `Cache-Control` header | `public, max-age=300`, or `private, max-age=300` when you sent a token or the message is for members only. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | The message is for members only and no token was sent, or the token is not valid here. |
| `403 church_suspended`  | The church is suspended, and the message is for members only. Only someone logged in there is told. |
| `404 not_found`  | There is no such church or message, the message may not be watched now, or these pages are a draft or no longer its pages. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/media/advent-3/sermon-pages/01a2861c-82c2-7232-a697-d82b23364521.pdf"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/media/advent-3/sermon-pages/01a2861c-82c2-7232-a697-d82b23364521.pdf",
  "https://watch.harborlight.example"
);

const answer = await fetch(url);
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/media/advent-3/sermon-pages/01a2861c-82c2-7232-a697-d82b23364521.pdf"

var request = URLRequest(url: url.url!)

let (data, _) = try await URLSession.shared
  .data(for: request)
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
    "message": "It has no such sermon pages."
  }
}
```
