# Change preferences

Changes the fields you send and leaves the rest as they are. A list you send takes the place of the whole list.

`PATCH /api/v1/churches/{church}/me/preferences`

Needs a login

**Deleted messages.** A message the church has deleted is left out of `my_list` in the answer. If you send the list back without it, it is still kept, and is there again if the church brings the message back.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `home_campus` text, or null | The id of one of the church’s campuses. `null` changes nothing. |
| `my_list` list of text, or null | The whole list, newest first. Each key is a kind and an id, such as `series:advent`, `message:advent-3` or `event:christmas-eve-5`. |
| `captions` object or , or null | How the person likes captions. It takes the place of what was kept, and may be up to 500 characters of JSON. |
| `autoplay` true or false, or null | Whether the next message starts by itself. |

## Response

`200`. All the preferences, as they are now.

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
| `400 bad_request`  | There is no such campus, the list is too long or has a key without a kind, or `captions` is not a small object. A body that is not valid JSON gets plain text. |
| `401 unauthorized`  | No token was sent, or it has ended, is unknown, is for another church, or its person is no longer a member. |
| `404 not_found`  | There is no church with this id. |
| `415`  | The body was not sent as `application/json`. The answer is plain text. |
| `422`  | The body is JSON, but a field is missing or has the wrong type. The answer is plain text. |

cURL:

```
curl -X PATCH "https://watch.harborlight.example/api/v1/churches/harbor-light/me/preferences" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: application/json" \
  -d '{
  "home_campus": "downtown",
  "autoplay": true
}'
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/me/preferences",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PATCH",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    "home_campus": "downtown",
    "autoplay": true
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/me/preferences"

var request = URLRequest(url: url.url!)
request.httpMethod = "PATCH"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "home_campus": "downtown",
  "autoplay": true
}
"""#.utf8)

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

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "No such campus."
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
Expected request with `Content-Type: application/json`
```

422:

```
Failed to deserialize the JSON body into the target type: autoplay: invalid type: string "no", expected a boolean at line 1 column 17
```
