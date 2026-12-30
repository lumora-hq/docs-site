# Get a message

Gives one message, in the same shape as in the catalogue. It also finds unlisted messages, which are in no list but open to anyone who has the id. A token adds the summary and frames of a message for members only.

`GET /api/v1/churches/{church}/media/{id}`

Login optional

**Reading again.** Send the last `ETag` in `If-None-Match`. An answer that has not changed costs a `304` and no body.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `If-None-Match` header | The `ETag` of the answer you have. When it is still current, you get `304` and no body. |
| `Authorization` header | `Bearer` and an access token. |

## Response

### 200

The message.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |
| `id` text | The message’s id. |
| `title` text | The message’s title. |
| `audience` text | Who it is for. A profile for children shows only `family`. Also `everyone`. |
| `visibility` text | Who may watch it. The catalogue never lists `unlisted` ones. Also `public`, `members`. |
| `series_id` text | The series it is in. Left out when it is in none. |
| `part` text | Its place in the series, in words. Left out when there is none. |
| `speaker_id` text | Who speaks. Left out when the church has not said. |
| `scripture` text | The scripture it is on. Left out when there is none. |
| `duration_ms` number | How long it is, in milliseconds. |
| `published_at` time | When it was published. |
| `description` text | What it is about. Empty when there is nothing. |
| `synopsis` text | One line about it. Left out when there is none. |
| `artwork` object | Its pictures. Without one of its own, a frame of the recording is used. For a message for members only, that frame is given only with a member’s token. |
| `artwork.tile` text | A wide picture for lists. A path from the server’s root, or a full URL. |
| `artwork.backdrop` text | A picture to put behind the page. A path from the server’s root, or a full URL. |
| `campus_ids` list of text | The campuses it belongs to. Pass over an id that is not in `campuses`. |
| `chapters` list | The parts of the recording. Left out when there are none. |
| `chapters[].title` text | The part’s title. |
| `chapters[].start_ms` number | Where it starts, in milliseconds. |
| `chapters[].kind` text | What the part is. Left out when it is not known. `message` is the sermon. Also `welcome`, `worship`, `scripture`, `prayer`, `announcements`, `communion`, `offering`, `other`. |
| `chapters[].thumbnail` text | A frame from the start of it, as a path from the server’s root. Left out when there is none you may see. |
| `captions` list | The caption tracks. Left out when there are none. |
| `captions[].language` text | The language’s code. |
| `captions[].name` text | The language’s name. |
| `captions[].format` text | Always `webvtt`. |
| `captions[].uri` text | Where the file is, as a path from the server’s root. |
| `captions[].translated` true or false | Always `true` when it is there: a model translated the track, and staff approved it. |
| `transcript` object | The approved transcript. Left out when there is none. |
| `transcript.language` text | The language’s code. |
| `transcript.uri` text | Where the file is, as a path from the server’s root. |
| `summary` object | The message in short. Left out when there is none, or when the message is for members only and you sent no member’s token. |
| `summary.summary` text | The summary. |
| `summary.questions` list of text | Questions for a small group. |
| `sermon_pages` object | The preacher’s pages, to read beside the recording. Left out when there are none published, or when the message is for members only and you sent no member’s token. |
| `sermon_pages.format` text | Always `pdf` for now. Take one you don’t know for no pages. |
| `sermon_pages.pages` number | How many pages it has. |
| `sermon_pages.uri` text | Where the file is, as a path from the server’s root. Other pages have another address. |
| `related` list | Messages like this one, best first, at most eight. Left out when the church does not have this on. |
| `related[].media_item_id` text | The other message’s id. |
| `related[].scripture` text | The chapter of the Bible both are on. Left out when there is none. |
| `playback` object | Where to play it from. |
| `playback.hls_url` text, or null | The playlist, as a path from the server’s root. It is `null` for a message for members only: ask for a playback address instead. |

### 304

Nothing changed since the answer whose tag you sent. There is no body.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | A token was sent, but it has ended, is unknown, is for another church, or its person is no longer a member. Log in again, or ask without a token. |
| `404 not_found`  | There is no such church or message, or the message may not be watched now. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/media/advent-3"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/media/advent-3",
  "https://watch.harborlight.example"
);

const answer = await fetch(url);
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/media/advent-3"

var request = URLRequest(url: url.url!)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "advent-3",
  "title": "Joy in the Wilderness",
  "audience": "family",
  "visibility": "public",
  "series_id": "advent",
  "part": "Week 3",
  "speaker_id": "marcus",
  "scripture": "Isaiah 35",
  "duration_ms": 2640000,
  "published_at": "2026-12-13T17:30:00Z",
  "description": "Isaiah 35 promises streams in the desert. Marcus Lee on a joy that doesn’t wait for the wilderness to end.",
  "synopsis": "The desert blooms: joy that grows in dry places.",
  "artwork": {
    "tile": "media/harbor-light/artwork/advent-3.tile.jpg",
    "backdrop": "media/harbor-light/artwork/pulpit.jpg"
  },
  "campus_ids": [
    "downtown"
  ],
  "chapters": [
    {
      "title": "Message",
      "start_ms": 1205000,
      "kind": "message",
      "thumbnail": "media/harbor-light/0193…/thumbnails/chapter-1205000.jpg"
    }
  ],
  "captions": [
    {
      "language": "en",
      "name": "English",
      "format": "webvtt",
      "uri": "api/v1/churches/harbor-light/media/advent-3/captions/en.vtt"
    }
  ],
  "transcript": {
    "language": "en",
    "uri": "api/v1/churches/harbor-light/media/advent-3/transcript.vtt"
  },
  "summary": {
    "summary": "Joy can grow in dry places, before the wilderness ends.",
    "questions": [
      "When have you helped build something with others?"
    ]
  },
  "sermon_pages": {
    "format": "pdf",
    "pages": 6,
    "uri": "api/v1/churches/harbor-light/media/advent-3/sermon-pages/01a2861c-82c2-7232-a697-d82b23364521.pdf"
  },
  "related": [
    {
      "media_item_id": "road-1",
      "scripture": "Luke 15"
    }
  ],
  "playback": {
    "hls_url": "media/harbor-light/0193…/hls/master.m3u8"
  }
}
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
    "message": "No such media item."
  }
}
```
