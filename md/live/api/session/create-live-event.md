# CreateLiveEvent

Schedules a service. The key must be allowed to schedule.

`gRPC lumora.live.v1.LiveSessionService/CreateLiveEvent`

A stream key that may schedule · One request, one reply

**The key needs the right.** Keys are made without it. The church gives it to one key at a time, and never to a key that is limited to one service.

## Request

| Field | What it is |
|---|---|
| `request_id` string, required | A UUID the client makes for this request. Required. It becomes the new service’s `live_event_id`, in lower case. Asking again with the same one and the same fields answers with the service already made, so a lost reply can be retried; with other fields, ALREADY_EXISTS. |
| `title` string, required | Required; one line of at most 120 characters, trimmed. |
| `scheduled_at` timestamp, required | When it starts: from an hour ago to a year ahead. |
| `campus_ids` list of string | Its campuses, by id; each must be one of the church’s. Empty for none. |
| `visibility` Visibility, required | Who may watch it. |

## Reply

| Field | What it is |
|---|---|
| `live_event` LiveEvent | The service, scheduled. |

## Errors

The reason is in the trailing metadata `lumora-live-reason`. The message is written for a person.

| Reason | What to do |
|---|---|
| `no-key` UNAUTHENTICATED | There is no `authorization`, or it isn’t a stream key. |
| `key-refused` UNAUTHENTICATED | The key is unknown or was revoked. Don’t ask again until someone gives you another. |
| `church-suspended` FAILED_PRECONDITION | The church is suspended on this server. |
| `not-permitted` PERMISSION_DENIED | The church hasn’t let this key schedule. |
| `invalid-argument` INVALID_ARGUMENT | A field is missing or doesn’t fit. |
| `request-reused` ALREADY_EXISTS | The `request_id` was used before, with other fields. Make a new one. |
| `rate-limited` RESOURCE_EXHAUSTED | A key may make 30 services an hour. Wait, then try again. |
| `unavailable` UNAVAILABLE | The server can’t answer now, or is stopping. Wait a little and try again. |

## Types

### Visibility

Who may watch a service.

| Value | What it means |
|---|---|
| `VISIBILITY_UNSPECIFIED` 0 | Not set. |
| `VISIBILITY_PUBLIC` 1 | Anyone. |
| `VISIBILITY_UNLISTED` 2 | Anyone with the link; never listed. |
| `VISIBILITY_MEMBERS` 3 | Members of the church, logged in. |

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
  "request_id": "5b0d4c1e-6a52-4f0b-9a77-3f1c8e2d9b10",
  "title": "Night of prayer",
  "scheduled_at": "2027-01-08T00:00:00Z",
  "campus_ids": [
    "downtown"
  ],
  "visibility": "VISIBILITY_MEMBERS"
}' \
  watch.harborlight.example:443 \
  lumora.live.v1.LiveSessionService/CreateLiveEvent
```

Proto:

```
message CreateLiveEventRequest {
  string request_id = 1;
  string title = 2;
  google.protobuf.Timestamp scheduled_at = 3;
  repeated string campus_ids = 4;
  Visibility visibility = 5;
}

message CreateLiveEventResponse {
  LiveEvent live_event = 1;
}
```

Reply:

```
{
  "live_event": {
    "live_event_id": "5b0d4c1e-6a52-4f0b-9a77-3f1c8e2d9b10",
    "title": "Night of prayer",
    "scheduled_at": "2027-01-08T00:00:00Z",
    "campus_ids": [
      "downtown"
    ],
    "visibility": "VISIBILITY_MEMBERS",
    "playback_state": "PLAYBACK_STATE_SCHEDULED",
    "accepts_stream_from": "2027-01-07T22:00:00Z"
  }
}
```
