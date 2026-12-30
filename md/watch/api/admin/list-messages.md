# List messages

Lists the church’s messages in any state, latest day first unless `sort` says otherwise. Each one says what the person asking may do with it and what waits for them.

`GET /api/v1/churches/{church}/admin/media`

Needs a login · Owner · Administrator · Media manager · Publisher

**Paging.** A message whose day changes while you page may be seen twice or not at all.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `limit` in the query, number | The most to return. Without it, all of them. |
| `cursor` in the query | The `next` of the answer before. Send the same filters and `sort` with it. |
| `page` in the query, number | Which page by its number, from 1, of `limit` each. One past the end is the last. Not together with `cursor`. |
| `q` in the query | Words that must all be in the title, in any case. |
| `state` in the query | Only messages in this state. `not_published` is `draft`, `in_review` and `scheduled`. `waiting` is what waits for the person asking. Without it, everything that is not deleted. Also `unpublished`. |
| `campus` in the query | Only messages of this campus, by its id. `none` is for those of the whole church. |
| `series` in the query | Only messages in this series, by its id. |
| `speaker` in the query | Only messages by this speaker, by their id. |
| `sort` in the query | The order. `newest`: the latest day first. `oldest`: the earliest day first. `title`: by title. It is `newest` if you leave it out. |
| `mine` in the query, true or false | `true` for only what the person asking may do something with. |
| `from` in the query, time | Only days from this moment on. |
| `until` in the query, time | Only days before this moment. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The messages.

| Field | What it is |
|---|---|
| `media_items` list | The messages on this page. |
| `media_items[].id` text | The message’s id. |
| `media_items[].version` number | Goes up when its fields or state change. Send it back as `expected_version`. |
| `media_items[].title` text | Its title. |
| `media_items[].publish_state` text | Where it is in publishing. One of `draft`, `in_review`, `scheduled`, `published`, `unpublished`. |
| `media_items[].visibility` text | Who may watch it once it is published. One of `public`, `unlisted`, `members`. |
| `media_items[].published_at` time, or null | When it was, or will be, published. |
| `media_items[].created_at` time | When it was made. |
| `media_items[].updated_at` time | When it last changed. |
| `media_items[].day` time | The day the list is ordered by, unless that is by title: when it is published, else when its service began, else when it was made. |
| `media_items[].duration_ms` number, or null | How long it is, in milliseconds. |
| `media_items[].series` object, or null | The series it is in. |
| `media_items[].series.id` text | The series’ id. |
| `media_items[].series.title` text | The series’ title. |
| `media_items[].part` text, or null | Its place in the series, such as “Week 5”. |
| `media_items[].speaker` object, or null | Who speaks. |
| `media_items[].speaker.id` text | The speaker’s id. |
| `media_items[].speaker.name` text | The speaker’s name. |
| `media_items[].campuses` list | The campuses it belongs to. Empty for the whole church. |
| `media_items[].campuses[].id` text | The campus’s id. |
| `media_items[].campuses[].name` text | The campus’s name. |
| `media_items[].asset` object or , or null | Its recording. |
| `media_items[].pending_asset` object or , or null | A new recording that takes over once it is processed. |
| `media_items[].upload` object or , or null | A recording still being sent for it. |
| `media_items[].sermon_pages` object or , or null | The preacher’s pages, for people to read beside the recording. `null` for none. |
| `media_items[].drafts` list | AI drafts nobody has decided on yet. |
| `media_items[].drafts[].id` text | The draft’s id. |
| `media_items[].drafts[].kind` text | What it is a draft of. One of `captions`, `chapters`, `details`, `summary`, `translation`, `poster`, `clips`. |
| `media_items[].drafts[].language` text, or null | Its language, for captions and translations. |
| `media_items[].drafts[].recording` text | Which recording it was made from. One of `current`, `replacement`. |
| `media_items[].waits` list of text | What waits for the person asking. One of `publish`, `drafts`, `recording`. |
| `media_items[].may` object | What the person asking may do with it. |
| `media_items[].may.change` true or false | Edit it, send it for review, upload to it and delete it. |
| `media_items[].may.publish` true or false | Publish it and take it down. |
| `media_items[].may.go_over` true or false | Decide on its drafts and watch it. |
| `media_items[].may.restore` true or false | Bring it back. Only ever `true` for a deleted one. |
| `media_items[].deleted` object, or null | When it was deleted. `null` if it is not. |
| `media_items[].deleted.at` time | When it was deleted. |
| `media_items[].deleted.gone_at` time | When the server may delete it for good. |
| `next` text, or null | Send as `cursor` for the next page. `null` on the last. |
| `page` number | Which page this is. Only when you asked for a `page`. |
| `total` number | How many messages there are of what you asked for. Only when you asked for a `page`. |
| `counts` object | How many there are under each filter. Not when you sent a `cursor`. Counts by `campus` and `mine`, whatever the other filters say. |
| `counts.all` number | Everything that is not deleted. |
| `counts.waiting` number | What waits for the person asking. |
| `counts.waiting_for` object | The same, by what for. One message can be in several. |
| `counts.waiting_for.publish` number | To be published. |
| `counts.waiting_for.drafts` number | With drafts to decide on. |
| `counts.waiting_for.recording` number | With a recording to send again. |
| `counts.not_published` number | Drafts, in review and scheduled. |
| `counts.published` number | Published. |
| `counts.unpublished` number | Taken down. |
| `counts.deleted` number | Deleted, and not yet gone. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `400 bad_request`  | `limit`, `cursor`, `page`, `state`, `sort` or `q` is not one the list takes. A number, `true` or `false`, or a time cannot be read (answered in plain text). |
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), or their role allows it only after a second step (`second_step_required`). |
| `404 not_found`  | There is no such church. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -G "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media" \
  --data-urlencode "limit=50" \
  --data-urlencode "q=christmas" \
  --data-urlencode "state=in_review" \
  --data-urlencode "campus=downtown" \
  --data-urlencode "from=2026-12-01T00:00:00Z" \
  --data-urlencode "until=2027-01-01T00:00:00Z" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media",
  "https://watch.harborlight.example"
);
url.searchParams.set("limit", "50");
url.searchParams.set("q", "christmas");
url.searchParams.set("state", "in_review");
url.searchParams.set("campus", "downtown");
url.searchParams.set("from", "2026-12-01T00:00:00Z");
url.searchParams.set("until", "2027-01-01T00:00:00Z");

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
url.path = "/api/v1/churches/harbor-light/admin/media"
url.queryItems = [
  .init(name: "limit", value: "50"),
  .init(name: "q", value: "christmas"),
  .init(name: "state", value: "in_review"),
  .init(name: "campus", value: "downtown"),
  .init(name: "from", value: "2026-12-01T00:00:00Z"),
  .init(name: "until", value: "2027-01-01T00:00:00Z"),
]

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "media_items": [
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
        "duration_ms": 3720000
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
      "deleted": null
    }
  ],
  "next": "1798146012000000000.christmas-eve",
  "counts": {
    "all": 214,
    "waiting": 3,
    "waiting_for": {
      "publish": 1,
      "drafts": 2,
      "recording": 1
    },
    "not_published": 4,
    "published": 205,
    "unpublished": 5,
    "deleted": 1
  }
}
```

400:

```
{
  "error": {
    "code": "bad_request",
    "message": "limit is 1 to 200."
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
    "message": "No such church."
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
