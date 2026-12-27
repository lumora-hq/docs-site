# Search by topic

Finds the moments in a church’s messages that speak of a subject, even in other words. It works for a church that has `topic_search` in its answer. With a member’s token it also finds moments in messages for members only.

`GET /api/v1/churches/{church}/ask`

Login optional

**When to ask.** A new question takes a second or so. Ask when the person has finished typing, not at each letter.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `q` in the query, required | A question or a subject. With fewer than two letters or digits, nothing is found. |
| `limit` in the query, number | The most moments to give. A number outside the range is moved to the nearest end of it. It is `12` if you leave it out. |
| `If-None-Match` header | The `ETag` of the answer you have. When it is still current, you get `304` and no body. |
| `Authorization` header | `Bearer` and an access token. |

## Response

### 200

The moments, best first, with at most three of one message. An empty list means nothing speaks of it.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |
| `query` text | What you asked, with extra spaces removed. |
| `moments` list | The moments that were found. |
| `moments[].media_item_id` text | The message’s id. |
| `moments[].title` text | The message’s title. |
| `moments[].words` text | What is said there, about a minute of it. |
| `moments[].score` number | How close it is to what you asked. Higher is better. |
| `moments[].start_ms` number | Where it starts in the message, in milliseconds. Left out when the transcript has no times. |
| `moments[].end_ms` number | Where it ends in the message, in milliseconds. Left out when the transcript has no times. |

### 304

Nothing changed since the answer whose tag you sent. There is no body.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | `q` is missing, or `limit` is not a whole number of zero or more. The answer is plain text. |
| `401 unauthorized`  | A token was sent, but it has ended, is unknown, is for another church, or its person is no longer a member. Log in again, or ask without a token. |
| `404 not_found`  | There is no such church, or the church or the server has no topic search. |
| `422 rejected`  | The question is longer than 200 characters. |
| `429 too_many_requests`  | More than 20 questions came from your address in a minute, or the server is busy. |
| `503 unavailable`  | The model that reads questions failed. Try again later. |

cURL:

```
curl -G "https://watch.harborlight.example/api/v1/churches/harbor-light/ask" \
  --data-urlencode "q=being rooted in love" \
  --data-urlencode "limit=12"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/ask",
  "https://watch.harborlight.example"
);
url.searchParams.set("q", "being rooted in love");
url.searchParams.set("limit", "12");

const answer = await fetch(url);
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/ask"
url.queryItems = [
  .init(name: "q", value: "being rooted in love"),
  .init(name: "limit", value: "12"),
]

var request = URLRequest(url: url.url!)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "query": "being rooted in love",
  "moments": [
    {
      "media_item_id": "rooted-3",
      "title": "Planted",
      "words": "And then he says: that ye, being rooted and grounded in love. Rooted is a gardener’s word…",
      "score": 0.613,
      "start_ms": 124100,
      "end_ms": 184700
    }
  ]
}
```

400:

```
Failed to deserialize query string: missing field `q`
```

401:

```
{
  "error": {
    "code": "unauthorized",
    "message": "This login has ended. Log in again."
  }
}
```

404:

```
{
  "error": {
    "code": "not_found",
    "message": "This church has no topic search."
  }
}
```

422:

```
{
  "error": {
    "code": "rejected",
    "message": "A question has at most 200 characters."
  }
}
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

503:

```
{
  "error": {
    "code": "unavailable",
    "message": "Topic search is not working just now."
  }
}
```
