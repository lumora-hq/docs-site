# Search messages

Finds messages by the words in their titles, scripture, descriptions and approved transcripts, and by speaker or series. With a member’s token it also searches the transcripts of messages for members only.

`GET /api/v1/churches/{church}/search`

Login optional

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `q` in the query, required | The words to look for. Every word must match, and the last may be the start of one. Only the first eight words count. |
| `limit` in the query, number | The most results of each kind. A number outside the range is moved to the nearest end of it. It is `20` if you leave it out. |
| `If-None-Match` header | The `ETag` of the answer you have. When it is still current, you get `304` and no body. |
| `Authorization` header | `Bearer` and an access token. |

## Response

### 200

What was found, best first. The lists are empty when nothing matches.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |
| `query` text | What you asked for. |
| `media_items` list | The messages that match. |
| `media_items[].id` text | The message’s id. |
| `media_items[].title` text | The message’s title. |
| `media_items[].score` number | How well it matches. Higher is better. |
| `media_items[].snippet` text | The best few words of the transcript, or of the description. |
| `media_items[].matched` text | `words` when the message’s own words matched, `speaker_or_series` when only its speaker’s or series’ name did. |
| `series` list | The series that match. |
| `series[].id` text | The series’ id. |
| `series[].title` text | The series’ title. |
| `speakers` list | The speakers who match. |
| `speakers[].id` text | The speaker’s id. |
| `speakers[].name` text | The speaker’s name. |

### 304

Nothing changed since the answer whose tag you sent. There is no body.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | `q` is missing, or `limit` is not a whole number. The answer is plain text. |
| `401 unauthorized`  | A token was sent, but it has ended, is unknown, is for another church, or its person is no longer a member. Log in again, or ask without a token. |
| `404 not_found`  | There is no church with this id. |

cURL:

```
curl -G "https://watch.harborlight.example/api/v1/churches/harbor-light/search" \
  --data-urlencode "q=joy wild" \
  --data-urlencode "limit=20"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/search",
  "https://watch.harborlight.example"
);
url.searchParams.set("q", "joy wild");
url.searchParams.set("limit", "20");

const answer = await fetch(url);
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/search"
url.queryItems = [
  .init(name: "q", value: "joy wild"),
  .init(name: "limit", value: "20"),
]

var request = URLRequest(url: url.url!)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "query": "joy wild",
  "media_items": [
    {
      "id": "advent-3",
      "title": "Joy in the Wilderness",
      "score": 0.61,
      "snippet": "a joy that doesn’t wait for the wilderness to end",
      "matched": "words"
    }
  ],
  "series": [
    {
      "id": "advent",
      "title": "Advent: Waiting Well"
    }
  ],
  "speakers": []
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
    "message": "No such church."
  }
}
```
