# Replace draft captions

Replaces the caption file of a captions or translation draft with staff’s corrections. Send the whole file.

`PUT /api/v1/churches/{church}/admin/media/{id}/drafts/{draft}/captions.vtt`

Needs a login · Owner · Administrator · Media manager · Publisher

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The message’s id. |
| `draft` in the path, required | The draft’s id. |
| `Authorization` header, required | `Bearer` and an access token. |

### Body

Sent as `text/vtt`.

## Response

`200`. The draft, as it is now.

| Field | What it is |
|---|---|
| `id` text | The draft’s id. |
| `kind` text | What it is a draft of. One of `captions`, `chapters`, `details`, `summary`, `translation`, `poster`, `clips`. |
| `language` text, or null | Its language, for captions and translations. |
| `status` text | Where it is. `superseded` means a newer one took its place. Also `draft`, `approved`, `rejected`. |
| `asset_id` text | The recording it was made from. |
| `recording` text | Whether that is the recording the message plays, or one waiting to replace it. One of `current`, `replacement`. |
| `content` object | What was drafted. Which fields are there depends on `kind`. |
| `content.cues` number | Captions and translations: how many cues. |
| `content.words` number | Captions: how many words. |
| `content.heard_language` text, or null | Captions: the language that was heard. |
| `content.audio_ms` number | Captions: how long the recording is, in milliseconds. |
| `content.times` text | Captions: `estimated` when a service gave words without times. |
| `content.chapters` list | Chapters: the parts, in order. |
| `content.chapters[].start_ms` number | Where it starts, in milliseconds. |
| `content.chapters[].kind` text | What the part is. `message` is the sermon. Also `welcome`, `worship`, `scripture`, `prayer`, `announcements`, `communion`, `offering`, `other`. |
| `content.chapters[].title` text | Its title. At most 80 characters. |
| `content.details` object | Details: what was drafted. |
| `content.details.title` text, or null | The title. At most 100 characters. |
| `content.details.synopsis` text, or null | One short line. At most 140 characters. |
| `content.details.description` text, or null | The description. At most 1,000 characters. |
| `content.details.scripture` text, or null | The scripture. At most 120 characters. |
| `content.details.speaker` object, or null | Who speaks. |
| `content.details.speaker.id` text, or null | The speaker’s id. `null` for someone not on the church’s list. |
| `content.details.speaker.name` text | Their name. |
| `content.summary` object | Summary: what was drafted. |
| `content.summary.summary` text | The summary. 1 to 1,500 characters. |
| `content.summary.questions` list of text | Questions for a small group. At most 8. |
| `content.translated_from` text | Translation: the language it was made from. |
| `content.sentences` number | Translation: how many sentences. |
| `content.untranslated_ms` list of number | Translation: moments where the words are still the original’s. |
| `content.clips` list | Clips: the moments, in order. |
| `content.clips[].start_ms` number | Where it starts, in milliseconds. |
| `content.clips[].end_ms` number | Where it ends, in milliseconds. |
| `content.clips[].title` text | Its title. At most 120 characters. |
| `content.clips[].words` text | What is said in it. Left out once its times are changed. |
| `content.at_ms` number | Poster: the frame that approving will use, in milliseconds. |
| `content.candidates` list | Poster: frames to choose from, best first. |
| `content.candidates[].at_ms` number | Where the frame is, in milliseconds. |
| `content.candidates[].shows` text | What is in it. |
| `content.candidates[].people` number | How many people are in it. |
| `content.candidates[].face` text | How well a face shows. One of `clear`, `small`, `turned_away`, `hidden`, `none`. |
| `content.candidates[].eyes` text | Whether the eyes are open. Also `closed`, `unclear`. |
| `content.candidates[].focus` text | How sharp it is. Also `soft`, `blurred`. |
| `content.candidates[].words` true or false | Whether there is writing in it. |
| `content.candidates[].appeal` number | How good it looks, 0 to 10. |
| `content.candidates[].picture_uri` text | Where the picture is, until someone decides. |
| `content.transcript` text | Whether it was made from an approved transcript or a drafted one. |
| `content.thinned` true or false | `true` when the recording was too long to read whole. |
| `content.elapsed_ms` number | How long making it took, in milliseconds. |
| `content.sent_to` object | The service that made it, if one did. |
| `content.sent_to.provider` text | The service’s id. |
| `content.sent_to.name` text | Its name. |
| `content.sent_to.host` text | Its address. |
| `content.sent_to.leaves_church` true or false | Whether it is outside the church’s network. |
| `content.usage` object | What the service says it took. |
| `content.usage.input_tokens` number | Tokens sent. |
| `content.usage.output_tokens` number | Tokens received. |
| `content.usage.audio_seconds` number | Seconds of sound. |
| `model` text | The program or service, and the model, that made it. |
| `edited` true or false | Whether staff changed it. |
| `created_at` time | When it was made. |
| `updated_at` time | When it last changed. |
| `reviewed_at` time, or null | When someone decided on it. |
| `reviewed_by` text, or null | The id of who decided. |
| `captions_uri` text | Where its caption file is. Only for captions and translations. |

## Errors

[What an error looks like](/watch/errors) is the same everywhere.

| Code | When |
|---|---|
| `401 unauthorized`  | There is no token, or it is unknown, expired, revoked or for another church. |
| `403 forbidden`  | The person has none of the roles for this (`forbidden`), their role allows it only after a second step (`second_step_required`), their role is limited to some campuses and this is not theirs alone (`campus_limited`), or the church is suspended (`church_suspended`). |
| `404 not_found`  | There is no such church, message or draft, or the draft has no captions. |
| `409 conflict`  | The draft is decided already (`conflict`), or the message is deleted (`deleted`). |
| `413`  | The body is larger than 2 MiB. Answered in plain text. |
| `422 rejected`  | The file is not WebVTT that can be used. The message says why. |
| `500 internal`  | Something failed on the server. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/captions.vtt" \
  -H "Authorization: Bearer lw_at_…" \
  -H "Content-Type: text/vtt" \
  --data-binary @part.bin
```

JavaScript:

```
const url = new URL(
  "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/captions.vtt",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_at_…",
    "Content-Type": "text/vtt",
  },
  body: part,
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/captions.vtt"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_at_…", forHTTPHeaderField: "Authorization")
request.setValue("text/vtt", forHTTPHeaderField: "Content-Type")
request.httpBody = part

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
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
  "edited": true,
  "created_at": "2026-12-17T22:25:45.155367Z",
  "updated_at": "2026-12-17T22:31:09.004211Z",
  "reviewed_at": null,
  "reviewed_by": null,
  "captions_uri": "api/v1/churches/harbor-light/admin/media/spurgeon-191-excerpt/drafts/01a2861c-82c2-7232-a697-d82b23364521/captions.vtt"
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
    "message": "This draft has no captions."
  }
}
```

409:

```
{
  "error": {
    "code": "conflict",
    "message": "This draft is approved already."
  }
}
```

413:

```
Failed to buffer the request body: length limit exceeded
```

422:

```
{
  "error": {
    "code": "rejected",
    "message": "This caption file has no cues that could be read."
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
