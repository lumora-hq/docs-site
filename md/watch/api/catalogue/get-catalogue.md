# Get the catalogue

Gives everything a church’s Watch app shows, in one answer: messages, series, live events, speakers and campuses. With a token you also get the person’s own `watch_progress`, and the pictures and summaries of messages for members only.

`GET /api/v1/churches/{church}/catalogue`

Login optional

**How often to ask.** The apps read the catalogue every 30 seconds while a screen that depends on it is open. Send the last `ETag` in `If-None-Match`: an answer that has not changed costs a `304` and no body.

**Paths.** Pictures, captions and streams are paths from the server’s root, unless they are full URLs. Resolve them against the address you reached the server at.

**Members only.** A message for members only is listed for everyone, with `hls_url` as `null`. Ask for a playback address with a member’s token to play it.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `If-None-Match` header | The `ETag` of the answer you have. When it is still current, you get `304` and no body. |
| `Authorization` header | `Bearer` and an access token. |

## Response

### 200

The catalogue, with only what may be watched or shown now.

| Field | What it is |
|---|---|
| `ETag` header | A tag for this answer. Send it back in `If-None-Match` next time. |
| `schema_version` number | The version of this shape. It is 1. |
| `organization_id` text | The church’s id. |
| `campuses` list | The church’s campuses. |
| `campuses[].id` text | The campus’s id. |
| `campuses[].name` text | The campus’s name. |
| `campuses[].kind` text | Whether people meet there or online. Also `in_person`. |
| `campuses[].time_zone` text | Its time zone, as an IANA name. |
| `campuses[].schedule` text | When it meets, in words. Empty when the church has not said. |
| `campuses[].color` text | The campus’s colour. As `#rrggbb`. |
| `speakers` list | The speakers that a listed message or live event names. |
| `speakers[].id` text | The speaker’s id. |
| `speakers[].name` text | The speaker’s name. |
| `speakers[].role` text | What they do at the church. Empty when the church has not said. |
| `speakers[].campus_id` text | Their campus. Empty when they have none, and it may not be in `campuses` any more. |
| `speakers[].bio` text | A few words about them. Left out when there are none. |
| `series` list | The series with at least one listed message. |
| `series[].id` text | The series’ id. |
| `series[].title` text | The series’ title. |
| `series[].kicker` text | A short line above the title. Left out when there is none. |
| `series[].kind` text | What the series is made of. One of `messages`, `study`, `worship`. |
| `series[].scripture` text | The scripture it is on. Left out when there is none. |
| `series[].subtitle` text | A line below the title, such as the number of messages. |
| `series[].message_count` number | How many messages the church says it has, which can be more than are listed yet. Otherwise how many are listed. |
| `series[].color` text | The series’ colour. As `#rrggbb`. |
| `series[].description` text | What it is about. Empty when there is nothing. |
| `series[].artwork` object | Its pictures. Those the church has not given are left out. |
| `series[].artwork.poster` text | A tall picture. A path from the server’s root, or a full URL. |
| `series[].artwork.tile` text | A wide picture. A path from the server’s root, or a full URL. |
| `series[].artwork.title` text | The title as a picture. A path from the server’s root, or a full URL. |
| `collections` list | The collections with something listed in them. |
| `collections[].id` text | The collection’s id. |
| `collections[].title` text | The collection’s title. |
| `collections[].subtitle` text | A line below the title. Left out when there is none. |
| `collections[].description` text | What it is about. Empty when there is nothing. |
| `collections[].color` text | The collection’s colour. As `#rrggbb`. |
| `collections[].artwork` object | Its pictures. Those the church has not given are left out. |
| `collections[].artwork.banner` text | A picture for the top of the page. A path from the server’s root, or a full URL. |
| `collections[].artwork.tile` text | A wide picture. A path from the server’s root, or a full URL. |
| `collections[].artwork.poster` text | A tall picture. A path from the server’s root, or a full URL. |
| `collections[].items` list | What is in it, in the church’s order. Only what is listed. |
| `collections[].items[].kind` text | What it is. One of `media_item`, `series`, `live_event`. |
| `collections[].items[].id` text | Its id. |
| `media_items` list | The messages that may be watched now, newest first. Unlisted ones are left out. |
| `media_items[].id` text | The message’s id. |
| `media_items[].title` text | The message’s title. |
| `media_items[].audience` text | Who it is for. A profile for children shows only `family`. Also `everyone`. |
| `media_items[].visibility` text | Who may watch it. The catalogue never lists `unlisted` ones. Also `public`, `members`. |
| `media_items[].series_id` text | The series it is in. Left out when it is in none. |
| `media_items[].part` text | Its place in the series, in words. Left out when there is none. |
| `media_items[].speaker_id` text | Who speaks. Left out when the church has not said. |
| `media_items[].scripture` text | The scripture it is on. Left out when there is none. |
| `media_items[].duration_ms` number | How long it is, in milliseconds. |
| `media_items[].published_at` time | When it was published. |
| `media_items[].description` text | What it is about. Empty when there is nothing. |
| `media_items[].synopsis` text | One line about it. Left out when there is none. |
| `media_items[].artwork` object | Its pictures. Without one of its own, a frame of the recording is used. For a message for members only, that frame is given only with a member’s token. |
| `media_items[].artwork.tile` text | A wide picture for lists. A path from the server’s root, or a full URL. |
| `media_items[].artwork.backdrop` text | A picture to put behind the page. A path from the server’s root, or a full URL. |
| `media_items[].campus_ids` list of text | The campuses it belongs to. Pass over an id that is not in `campuses`. |
| `media_items[].chapters` list | The parts of the recording. Left out when there are none. |
| `media_items[].chapters[].title` text | The part’s title. |
| `media_items[].chapters[].start_ms` number | Where it starts, in milliseconds. |
| `media_items[].chapters[].kind` text | What the part is. Left out when it is not known. `message` is the sermon. Also `welcome`, `worship`, `scripture`, `prayer`, `announcements`, `communion`, `offering`, `other`. |
| `media_items[].chapters[].thumbnail` text | A frame from the start of it, as a path from the server’s root. Left out when there is none you may see. |
| `media_items[].captions` list | The caption tracks. Left out when there are none. |
| `media_items[].captions[].language` text | The language’s code. |
| `media_items[].captions[].name` text | The language’s name. |
| `media_items[].captions[].format` text | Always `webvtt`. |
| `media_items[].captions[].uri` text | Where the file is, as a path from the server’s root. |
| `media_items[].captions[].translated` true or false | Always `true` when it is there: a model translated the track, and staff approved it. |
| `media_items[].transcript` object | The approved transcript. Left out when there is none. |
| `media_items[].transcript.language` text | The language’s code. |
| `media_items[].transcript.uri` text | Where the file is, as a path from the server’s root. |
| `media_items[].summary` object | The message in short. Left out when there is none, or when the message is for members only and you sent no member’s token. |
| `media_items[].summary.summary` text | The summary. |
| `media_items[].summary.questions` list of text | Questions for a small group. |
| `media_items[].sermon_pages` object | The preacher’s pages, to read beside the recording. Left out when there are none published, or when the message is for members only and you sent no member’s token. |
| `media_items[].sermon_pages.format` text | Always `pdf` for now. Take one you don’t know for no pages. |
| `media_items[].sermon_pages.pages` number | How many pages it has. |
| `media_items[].sermon_pages.uri` text | Where the file is, as a path from the server’s root. Other pages have another address. |
| `media_items[].related` list | Messages like this one, best first, at most eight. Left out when the church does not have this on. |
| `media_items[].related[].media_item_id` text | The other message’s id. |
| `media_items[].related[].scripture` text | The chapter of the Bible both are on. Left out when there is none. |
| `media_items[].playback` object | Where to play it from. |
| `media_items[].playback.hls_url` text, or null | The playlist, as a path from the server’s root. It is `null` for a message for members only: ask for a playback address instead. |
| `live_events` list | Live events that are on now, to come, or ended in the last twelve hours, in order of time. |
| `live_events[].id` text | The live event’s id. |
| `live_events[].title` text | Its title. |
| `live_events[].short_title` text | A shorter title. Left out when there is none. |
| `live_events[].service_name` text | What the service is called. The title, when the church has not said. |
| `live_events[].kind` text | What kind of event it is. One of `service`, `rebroadcast`, `special`. |
| `live_events[].audience` text | Who it is for. A profile for children shows only `family`. Also `everyone`. |
| `live_events[].visibility` text | Who may watch it. One of `public`, `members`. |
| `live_events[].simulcast_of` text | The live event whose stream this one shows. Left out when it has its own. |
| `live_events[].host_id` text | The speaker who hosts it for people at home. Left out when there is none. |
| `live_events[].speaker_id` text | Who speaks. Left out when the church has not said. |
| `live_events[].media_item_id` text | The message its recording became. Left out until that message is listed. |
| `live_events[].description` text | What it is about. Left out when there is nothing. |
| `live_events[].artwork` object | Its pictures. Those the church has not given are left out. |
| `live_events[].artwork.tile` text | A wide picture for lists. A path from the server’s root, or a full URL. |
| `live_events[].artwork.backdrop` text | A picture to put behind the page. A path from the server’s root, or a full URL. |
| `live_events[].doors_open_minutes` number | How many minutes before the start the doors open. Left out when the church has not said. |
| `live_events[].campus_ids` list of text | The campuses it belongs to. |
| `live_events[].scheduled_at` time | When it starts. |
| `live_events[].ends_at` time | When it is due to end. Without a time from the church, 75 minutes after the start. |
| `live_events[].playback_state` text | Whether it is to come, on now, or over. One of `scheduled`, `live`, `ended`. |
| `live_events[].service_order` list | The parts of the service, in order. Left out when there are none. |
| `live_events[].service_order[].title` text | The part’s title. |
| `live_events[].service_order[].planned_minutes` number | How many minutes it is planned to take. |
| `live_events[].playback` object | Where to play it from. |
| `live_events[].playback.hls_url` text, or null | The live playlist, as a path from the server’s root. It is `null` when the service is not live or is for members only. |
| `watch_progress` list | Where the person got to in each listed message, newest first. Empty without a token. |
| `watch_progress[].media_item_id` text | The message’s id. |
| `watch_progress[].position_ms` number | Where they got to, in milliseconds. |
| `watch_progress[].completed` true or false | Whether they finished it. |
| `watch_progress[].updated_at` time | When it was last saved, by the server’s clock. |
| `watch_progress[].device` text | What they watched on. Empty when it is not known. |
| `scripture_books` list | The colours the church gives to books of the Bible. |
| `scripture_books[].name` text | The book’s name. |
| `scripture_books[].background` text | The colour behind the name. As `#rrggbb`. |
| `scripture_books[].foreground` text | The colour of the name. As `#rrggbb`. |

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
| `404 not_found`  | There is no church with this id. |

cURL:

```
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/catalogue"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/catalogue",
  "https://watch.harborlight.example"
);

const answer = await fetch(url);
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/catalogue"

var request = URLRequest(url: url.url!)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "schema_version": 1,
  "organization_id": "harbor-light",
  "campuses": [
    {
      "id": "downtown",
      "name": "Downtown",
      "kind": "in_person",
      "time_zone": "America/New_York",
      "schedule": "Sundays at 10:30 AM",
      "color": "#1b2a4a"
    }
  ],
  "speakers": [
    {
      "id": "marcus",
      "name": "Marcus Lee",
      "role": "Teaching Pastor",
      "campus_id": "downtown",
      "bio": "Marcus teaches at Downtown and leads the church’s Bible studies."
    }
  ],
  "series": [
    {
      "id": "advent",
      "title": "Advent: Waiting Well",
      "kicker": "ADVENT",
      "kind": "messages",
      "scripture": "Isaiah, Luke",
      "subtitle": "4 messages · 2026",
      "message_count": 4,
      "color": "#1d2a6b",
      "description": "Four Sundays of waiting with hope, from Isaiah’s light to the manger.",
      "artwork": {
        "poster": "media/harbor-light/artwork/advent.poster.jpg",
        "tile": "media/harbor-light/artwork/advent.tile.jpg",
        "title": "media/harbor-light/artwork/advent.title.png"
      }
    }
  ],
  "collections": [
    {
      "id": "advent-christmas",
      "title": "Advent and Christmas",
      "description": "The whole season in one place, from the first candle to Christmas Eve.",
      "color": "#1d2a6b",
      "artwork": {
        "banner": "media/harbor-light/artwork/advent-christmas.banner.jpg"
      },
      "items": [
        {
          "kind": "series",
          "id": "advent"
        },
        {
          "kind": "media_item",
          "id": "advent-3"
        }
      ],
      "subtitle": "Waiting Well, Christmas Eve"
    }
  ],
  "media_items": [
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
  ],
  "live_events": [
    {
      "id": "christmas-eve-5",
      "title": "Christmas Eve Candlelight",
      "short_title": "Christmas Eve",
      "service_name": "Christmas Eve Candlelight",
      "kind": "service",
      "audience": "family",
      "visibility": "public",
      "description": "Carols, the Christmas story and candle lighting.",
      "artwork": {
        "tile": "media/harbor-light/artwork/christmas-eve.tile.jpg"
      },
      "campus_ids": [
        "downtown"
      ],
      "scheduled_at": "2026-12-24T22:00:00Z",
      "ends_at": "2026-12-24T23:00:00Z",
      "playback_state": "scheduled",
      "service_order": [
        {
          "title": "Carols",
          "planned_minutes": 20
        }
      ],
      "playback": {
        "hls_url": null
      }
    }
  ],
  "watch_progress": [
    {
      "media_item_id": "advent-3",
      "position_ms": 1274000,
      "completed": false,
      "updated_at": "2026-12-17T15:00:00Z",
      "device": "Apple TV"
    }
  ],
  "scripture_books": [
    {
      "name": "Isaiah",
      "background": "#1b2a4a",
      "foreground": "#dfe6f7"
    }
  ]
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
    "message": "No such church."
  }
}
```
