# Get a message

Returns one message with everything staff need, published or not, deleted or not. It has the recordings’ captions, chapters and pictures.

`GET /api/v1/churches/{church}/admin/media/{id}`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The message.

| Field | What it is |
|---|---|
| `id` text | The message’s id. |
| `version` number | Goes up when its fields or state change. Send it back as `expected_version`. |
| `title` text | Its title. |
| `publish_state` text | Where it is in publishing. One of `draft`, `in_review`, `scheduled`, `published`, `unpublished`. |
| `visibility` text | Who may watch it once it is published. One of `public`, `unlisted`, `members`. |
| `published_at` time, or null | When it was, or will be, published. |
| `created_at` time | When it was made. |
| `updated_at` time | When it last changed. |
| `day` time | The day the list is ordered by, unless that is by title: when it is published, else when its service began, else when it was made. |
| `duration_ms` number, or null | How long it is, in milliseconds. |
| `series` object, or null | The series it is in. |
| `series.id` text | The series’ id. |
| `series.title` text | The series’ title. |
| `part` text, or null | Its place in the series, such as “Week 5”. |
| `speaker` object, or null | Who speaks. |
| `speaker.id` text | The speaker’s id. |
| `speaker.name` text | The speaker’s name. |
| `campuses` list | The campuses it belongs to. Empty for the whole church. |
| `campuses[].id` text | The campus’s id. |
| `campuses[].name` text | The campus’s name. |
| `asset` object or , or null | Its recording. |
| `pending_asset` object or , or null | A new recording that takes over once it is processed. |
| `upload` object or , or null | A recording still being sent for it. |
| `sermon_pages` object or , or null | The preacher’s pages, for people to read beside the recording. `null` for none. |
| `drafts` list | AI drafts nobody has decided on yet. |
| `drafts[].id` text | The draft’s id. |
| `drafts[].kind` text | What it is a draft of. One of `captions`, `chapters`, `details`, `summary`, `translation`, `poster`, `clips`. |
| `drafts[].language` text, or null | Its language, for captions and translations. |
| `drafts[].recording` text | Which recording it was made from. One of `current`, `replacement`. |
| `waits` list of text | What waits for the person asking. One of `publish`, `drafts`, `recording`. |
| `may` object | What the person asking may do with it. |
| `may.change` true or false | Edit it, send it for review, upload to it and delete it. |
| `may.publish` true or false | Publish it and take it down. |
| `may.go_over` true or false | Decide on its drafts and watch it. |
| `may.restore` true or false | Bring it back. Only ever `true` for a deleted one. |
| `deleted` object, or null | When it was deleted. `null` if it is not. |
| `deleted.at` time | When it was deleted. |
| `deleted.gone_at` time | When the server may delete it for good. |
| `synopsis` text, or null | One short line about it. |
| `description` text, or null | Its description. |
| `position` number | Its place among the messages of its series. |
| `scripture` text, or null | The scripture it is on. |
| `audience` text | Who it is for. One of `everyone`, `family`. |
| `artwork` object | Its pictures as they were given: keys, not addresses. |
| `summary` object or , or null | Its summary and questions. |
| `transcript` object, or null | Its transcript, in short. |
| `transcript.language` text, or null | Its language. |
| `transcript.words` number | How many words it has. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), or their role allows it only after a second step (`second_step_required`). |
| `404 not_found`  | There is no such church or message. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/christmas-eve" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/christmas-eve",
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
url.path = "/api/v1/churches/harbor-light/admin/media/christmas-eve"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "id": "christmas-eve",
  "version": 4,
  "title": "Christmas Eve",
  "publish_state": "in_review",
  "visibility": "public",
  "published_at": null,
  "created_at": "2026-12-24T22:41:10Z",
  "updated_at": "2026-12-24T23:10:04Z",
  "day": "2026-12-24T21:00:12Z",
  "duration_ms": 3720000,
  "series": {
    "id": "light",
    "title": "Light in the Window"
  },
  "part": "Week 5",
  "speaker": {
    "id": "anneke-vos",
    "name": "Anneke Vos"
  },
  "campuses": [
    {
      "id": "downtown",
      "name": "Downtown"
    }
  ],
  "asset": {
    "id": "01a2861b-faa8-7094-b403-1641f47478aa",
    "state": "ready",
    "error": null,
    "duration_ms": 3720000,
    "origin": "live_recording",
    "file_name": null,
    "size_bytes": 4831838208,
    "created_at": "2026-12-24T22:41:10Z",
    "recorded_at": "2026-12-24T21:00:12Z",
    "captions": [
      {
        "language": "en",
        "name": "English",
        "source": "generated",
        "approved": true,
        "uri": "api/v1/churches/harbor-light/admin/media/christmas-eve/captions/en.vtt?recording=current"
      }
    ],
    "chapters": [
      {
        "start_ms": 0,
        "kind": "welcome",
        "title": "Welcome"
      }
    ],
    "poster_uri": "api/v1/churches/harbor-light/admin/media/christmas-eve/poster?recording=current"
  },
  "pending_asset": null,
  "upload": null,
  "drafts": [
    {
      "id": "01a2861c-82c2-7232-a697-d82b23364521",
      "kind": "captions",
      "language": "en",
      "recording": "current"
    }
  ],
  "waits": [
    "publish",
    "drafts"
  ],
  "may": {
    "change": true,
    "publish": true,
    "go_over": true,
    "restore": false
  },
  "sermon_pages": {
    "id": "01a2861c-91d0-7f05-8a4e-3b1c55d0e7aa",
    "state": "draft",
    "file_name": "Christmas Eve.pdf",
    "pages": 6,
    "size_bytes": 1840220,
    "created_at": "2026-12-24T23:02:11Z",
    "published_at": null
  },
  "deleted": null,
  "synopsis": null,
  "description": null,
  "position": 5,
  "scripture": "Luke 2",
  "audience": "everyone",
  "artwork": {},
  "summary": null,
  "transcript": {
    "language": "en",
    "words": 5120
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

403:

```
{
  "error": {
    "code": "forbidden",
    "message": "This needs one of these roles at the church: owner, administrator, media_manager, owner, administrator, publisher."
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

500:

```
{
  "error": {
    "code": "internal",
    "message": "Something went wrong on the server."
  }
}
```
