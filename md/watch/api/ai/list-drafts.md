# List drafts

Lists the drafts made from a message’s recordings, newest first, and the last twenty AI jobs for them.

`GET /api/v1/churches/{church}/admin/media/{id}/drafts`

Needs a login · Owner · Administrator · Media manager · Publisher

**Jobs that do not run.** A job that stays `queued` means the server has no model for it. `cancelled` means the feature was turned off first, or the recording has no sound.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

## Response

`200`. The drafts and jobs.

| Field | What it is |
|---|---|
| `media_item_id` text | The message’s id. |
| `drafts` list | The drafts. |
| `drafts[].id` text | The draft’s id. |
| `drafts[].kind` text | What it is a draft of. One of `captions`, `chapters`, `details`, `summary`, `translation`, `poster`, `clips`. |
| `drafts[].language` text, or null | Its language, for captions and translations. |
| `drafts[].status` text | Where it is. `superseded` means a newer one took its place. Also `draft`, `approved`, `rejected`. |
| `drafts[].asset_id` text | The recording it was made from. |
| `drafts[].recording` text | Whether that is the recording the message plays, or one waiting to replace it. One of `current`, `replacement`. |
| `drafts[].content` object | What was drafted. Which fields are there depends on `kind`. |
| `drafts[].content.cues` number | Captions and translations: how many cues. |
| `drafts[].content.words` number | Captions: how many words. |
| `drafts[].content.heard_language` text, or null | Captions: the language that was heard. |
| `drafts[].content.audio_ms` number | Captions: how long the recording is, in milliseconds. |
| `drafts[].content.times` text | Captions: `estimated` when a service gave words without times. |
| `drafts[].content.chapters` list | Chapters: the parts, in order. |
| `drafts[].content.chapters[].start_ms` number | Where it starts, in milliseconds. |
| `drafts[].content.chapters[].kind` text | What the part is. `message` is the sermon. Also `welcome`, `worship`, `scripture`, `prayer`, `announcements`, `communion`, `offering`, `other`. |
| `drafts[].content.chapters[].title` text | Its title. At most 80 characters. |
| `drafts[].content.details` object | Details: what was drafted. |
| `drafts[].content.details.title` text, or null | The title. At most 100 characters. |
| `drafts[].content.details.synopsis` text, or null | One short line. At most 140 characters. |
| `drafts[].content.details.description` text, or null | The description. At most 1,000 characters. |
| `drafts[].content.details.scripture` text, or null | The scripture. At most 120 characters. |
| `drafts[].content.details.speaker` object, or null | Who speaks. |
| `drafts[].content.summary` object | Summary: what was drafted. |
| `drafts[].content.summary.summary` text | The summary. 1 to 1,500 characters. |
| `drafts[].content.summary.questions` list of text | Questions for a small group. At most 8. |
| `drafts[].content.translated_from` text | Translation: the language it was made from. |
| `drafts[].content.sentences` number | Translation: how many sentences. |
| `drafts[].content.untranslated_ms` list of number | Translation: moments where the words are still the original’s. |
| `drafts[].content.clips` list | Clips: the moments, in order. |
| `drafts[].content.clips[].start_ms` number | Where it starts, in milliseconds. |
| `drafts[].content.clips[].end_ms` number | Where it ends, in milliseconds. |
| `drafts[].content.clips[].title` text | Its title. At most 120 characters. |
| `drafts[].content.clips[].words` text | What is said in it. Left out once its times are changed. |
| `drafts[].content.at_ms` number | Poster: the frame that approving will use, in milliseconds. |
| `drafts[].content.candidates` list | Poster: frames to choose from, best first. |
| `drafts[].content.candidates[].at_ms` number | Where the frame is, in milliseconds. |
| `drafts[].content.candidates[].shows` text | What is in it. |
| `drafts[].content.candidates[].people` number | How many people are in it. |
| `drafts[].content.candidates[].face` text | How well a face shows. One of `clear`, `small`, `turned_away`, `hidden`, `none`. |
| `drafts[].content.candidates[].eyes` text | Whether the eyes are open. Also `closed`, `unclear`. |
| `drafts[].content.candidates[].focus` text | How sharp it is. Also `soft`, `blurred`. |
| `drafts[].content.candidates[].words` true or false | Whether there is writing in it. |
| `drafts[].content.candidates[].appeal` number | How good it looks, 0 to 10. |
| `drafts[].content.candidates[].picture_uri` text | Where the picture is, until someone decides. |
| `drafts[].content.transcript` text | Whether it was made from an approved transcript or a drafted one. |
| `drafts[].content.thinned` true or false | `true` when the recording was too long to read whole. |
| `drafts[].content.elapsed_ms` number | How long making it took, in milliseconds. |
| `drafts[].content.sent_to` object | The service that made it, if one did. |
| `drafts[].content.sent_to.provider` text | The service’s id. |
| `drafts[].content.sent_to.name` text | Its name. |
| `drafts[].content.sent_to.host` text | Its address. |
| `drafts[].content.sent_to.leaves_church` true or false | Whether it is outside the church’s network. |
| `drafts[].content.usage` object | What the service says it took. |
| `drafts[].content.usage.input_tokens` number | Tokens sent. |
| `drafts[].content.usage.output_tokens` number | Tokens received. |
| `drafts[].content.usage.audio_seconds` number | Seconds of sound. |
| `drafts[].model` text | The program or service, and the model, that made it. |
| `drafts[].edited` true or false | Whether staff changed it. |
| `drafts[].created_at` time | When it was made. |
| `drafts[].updated_at` time | When it last changed. |
| `drafts[].reviewed_at` time, or null | When someone decided on it. |
| `drafts[].reviewed_by` text, or null | The id of who decided. |
| `drafts[].captions_uri` text | Where its caption file is. Only for captions and translations. |
| `jobs` list | The jobs, newest first. |
| `jobs[].id` text | The job’s id. |
| `jobs[].job_type` text | What it does. One of `transcribe`, `detect_chapters`, `draft_details`, `draft_summary`, `index_transcript`, `translate_captions`, `pick_poster`, `suggest_clips`. |
| `jobs[].status` text | How far it is. One of `queued`, `running`, `succeeded`, `failed`, `cancelled`. |
| `jobs[].error` text, or null | Why it failed. |
| `jobs[].created_at` time | When it was asked for. |
| `jobs[].updated_at` time | When it last changed. |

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
curl "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts" \
  -H "Authorization: Bearer lw_at_…"
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts",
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
url.path = "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "media_item_id": "spurgeon-191-excerpt",
  "drafts": [
    {
      "id": "01a2861c-82c2-7232-a697-d82b23364521",
      "kind": "captions",
      "language": "en",
      "status": "draft",
      "asset_id": "01a2861b-faa8-7094-b403-1641f47478aa",
      "recording": "current",
      "content": {
        "cues": 71,
        "words": 728,
        "heard_language": "en",
        "audio_ms": 300000,
        "elapsed_ms": 19444
      },
      "model": "whisper.cpp 1.9.6, ggml-large-v3-turbo-q5_0.bin",
      "edited": false,
      "created_at": "2026-12-17T22:25:45.155367Z",
      "updated_at": "2026-12-17T22:25:45.155367Z",
      "reviewed_at": null,
      "reviewed_by": null,
      "captions_uri": "api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/captions.vtt"
    }
  ],
  "jobs": [
    {
      "id": "01a2861c-325c-7b1e-8f42-6d0a93c5e718",
      "job_type": "transcribe",
      "status": "succeeded",
      "error": null,
      "created_at": "2026-12-17T22:25:24.571001Z",
      "updated_at": "2026-12-17T22:25:45.158611Z"
    }
  ]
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
