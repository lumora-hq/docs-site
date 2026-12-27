# WatchLiveEvent

Sends a service’s state at once, again each time it changes, and again every 30 seconds while nothing does. It ends, after saying so, when the service is archived or cancelled; and when the server stops (UNAVAILABLE), the key is revoked (UNAUTHENTICATED) or the service is gone (NOT_FOUND).

`gRPC lumora.live.v1.LiveSessionService/WatchLiveEvent`

Any stream key · One request, a stream of replies

**Quiet is a sign too.** The state comes again every 30 seconds. If nothing has come for longer than that, open the stream again.

## Request

| Field | What it is |
|---|---|
| `live_event_id` string | The service. Leave it empty to follow whichever one a stream naming none would go to. |

## Reply

| Field | What it is |
|---|---|
| `live_event` LiveEvent | The service. Absent only when `live_event_id` was empty and a stream naming none would go to no service now. |

## Errors

The reason is in the trailing metadata `lumora-live-reason`. The message is written for a person.

| Reason | What to do |
|---|---|
| `no-key` UNAUTHENTICATED | There is no `authorization`, or it isn’t a stream key. |
| `key-refused` UNAUTHENTICATED | The key is unknown or was revoked. Don’t ask again until someone gives you another. |
| `church-suspended` FAILED_PRECONDITION | The church is suspended on this server. |
| `not-found` NOT_FOUND | There is no such service for this key. |
| `unavailable` UNAVAILABLE | The server can’t answer now, or is stopping. Wait a little and try again. |

## Types

### LiveEvent

A service, before, while and after it is on.

| Field | What it is |
|---|---|
| `live_event_id` string | Its id: letters, digits, `-` and `_`. A stream names it by this. |
| `title` string | What the service is called. |
| `scheduled_at` timestamp | When it starts. |
| `ends_at` timestamp | When it is planned to end. Absent when not planned. |
| `campus_ids` list of string | The campuses it is for, by the ids that `GetConnection` gives. |
| `visibility` Visibility | Who may watch it. |
| `playback_state` PlaybackState | Where it is in its life. |
| `accepts_stream` bool | Whether a stream from this key naming it would be taken now. |
| `accepts_stream_from` timestamp | When it begins to take a stream, while it does not yet. Absent otherwise. |
| `streamed_by_this_key` bool | A stream from this key is on it now. |
| `streamed_by_another_key` bool | A stream from another key is on it now: another stream naming it, or sent to it, is refused until that one ends. |
| `problem` string | Why it failed, in words for a person, when the server knows. |

### Visibility

Who may watch a service.

| Value | What it means |
|---|---|
| `VISIBILITY_UNSPECIFIED` 0 | Not set. |
| `VISIBILITY_PUBLIC` 1 | Anyone. |
| `VISIBILITY_UNLISTED` 2 | Anyone with the link; never listed. |
| `VISIBILITY_MEMBERS` 3 | Members of the church, logged in. |

### PlaybackState

Where a service is in its life.

| Value | What it means |
|---|---|
| `PLAYBACK_STATE_UNSPECIFIED` 0 | Not set. |
| `PLAYBACK_STATE_SCHEDULED` 1 | Made, not yet streamed. |
| `PLAYBACK_STATE_STARTING` 2 | A stream has arrived; live HLS is not ready yet. |
| `PLAYBACK_STATE_LIVE` 3 | Viewers can watch it. |
| `PLAYBACK_STATE_ENDED` 4 | The stream ended; its recording is being processed. It can be streamed to again. |
| `PLAYBACK_STATE_ARCHIVED` 5 | Its recording is in the library. It takes no more streams. |
| `PLAYBACK_STATE_FAILED` 6 | Its stream or its recording failed. It can be streamed to again. |
| `PLAYBACK_STATE_CANCELLED` 7 | Called off. It takes no streams. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/live/v1/session.proto \
  -H "authorization: Bearer lumora_live_…" \
  -d '{
  "live_event_id": "christmas-eve"
}' \
  watch.harborlight.example:443 \
  lumora.live.v1.LiveSessionService/WatchLiveEvent
```

Proto:

```
message WatchLiveEventRequest {
  string live_event_id = 1;
}

message WatchLiveEventResponse {
  LiveEvent live_event = 1;
}
```

Reply:

```
{
  "live_event": {
    "live_event_id": "christmas-eve",
    "title": "Christmas Eve",
    "scheduled_at": "2026-12-24T23:00:00Z",
    "campus_ids": [
      "downtown"
    ],
    "visibility": "VISIBILITY_PUBLIC",
    "playback_state": "PLAYBACK_STATE_LIVE",
    "accepts_stream": true,
    "streamed_by_this_key": true
  }
}
```
