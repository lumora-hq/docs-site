# LiveEventService.Update

Replaces what the church says of a service.

`gRPC lumora.platform.v1.LiveEventService/Update`

Producer, media manager, administrator or owner · One request, one reply

**Send all of them.** What you send replaces what was there. Read it, change what you want, and send everything back.

**After it begins.** The start and end can be changed only while it is scheduled. A cancelled one can’t be changed at all.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

**Roles for some campuses.** Someone whose role is limited can change only what belongs to those campuses alone. They can read everything.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `live_event_id` string, required | The service’s id. |
| `expected_version` string, required | The `version` you read. |
| `details` LiveEventDetails, required | All of them: what you read, changed. |

## Reply

| Field | What it is |
|---|---|
| `live_event` LiveEvent | The service, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it, or only for other campuses. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `VERSION_MOVED` ABORTED | Someone changed it since you read it. Read it again. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `CANCELLED` FAILED_PRECONDITION | It was cancelled, and can’t be changed. |
| `NOT_SCHEDULED` FAILED_PRECONDITION | It has begun, so its start and end can’t be changed. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### LiveEventDetails

What the people who keep the schedule decide.

| Field | What it is |
|---|---|
| `title` string, required | 1 to 120 characters, on one line. |
| `short_title` string | “Christmas Eve”, for narrow places. At most 60 characters; may be empty. |
| `service_name` string | “9:00 AM Service”. At most 120 characters; may be empty. |
| `description` string | At most 4,000 characters; may be empty. |
| `kind` LiveEventKind | What it is. |
| `audience` Audience | Whom it is for. |
| `visibility` Visibility, required | Who may watch it. |
| `scheduled_at` timestamp, required | When it starts: at most two years ahead. |
| `ends_at` timestamp | When it ends, if the church says: after it starts. |
| `campus_ids` list of string | The campuses it is for. None is fine. It may name a retired one only if it did before. |
| `doors_open_minutes` int32, one of these | How long before it starts its stream opens: 0 to 240. |

### LiveEvent

A service, as it is kept.

| Field | What it is |
|---|---|
| `live_event_id` string | The service’s id. |
| `details` LiveEventDetails | What the church says of it. |
| `playback_state` PlaybackState | Where it is in its life. |
| `version` string | What an Update names as `expected_version`. |
| `created_at` timestamp | When it was made. |
| `updated_at` timestamp | When it was last changed. |

### LiveEventKind

What a service is.

| Value | What it means |
|---|---|
| `LIVE_EVENT_KIND_UNSPECIFIED` 0 | Not set: a service. |
| `LIVE_EVENT_KIND_SERVICE` 1 | A service. |
| `LIVE_EVENT_KIND_REBROADCAST` 2 | One that is shown again. |
| `LIVE_EVENT_KIND_SPECIAL` 3 | A special event. |

### Audience

Whom a service is for. A Kids profile shows only the family ones.

| Value | What it means |
|---|---|
| `AUDIENCE_UNSPECIFIED` 0 | Not set: everyone. |
| `AUDIENCE_EVERYONE` 1 | Everyone. |
| `AUDIENCE_FAMILY` 2 | Families too. |

### Visibility

Who may watch a live event.

| Value | What it means |
|---|---|
| `VISIBILITY_UNSPECIFIED` 0 | Not set. |
| `VISIBILITY_PUBLIC` 1 | Anyone. |
| `VISIBILITY_UNLISTED` 2 | Anyone with the link; never listed. |
| `VISIBILITY_MEMBERS` 3 | Members of the church who are logged in. |

### PlaybackState

Where a service is in its life.

| Value | What it means |
|---|---|
| `PLAYBACK_STATE_UNSPECIFIED` 0 | Not set. |
| `PLAYBACK_STATE_SCHEDULED` 1 | Still to come. |
| `PLAYBACK_STATE_STARTING` 2 | On now, and waiting for a picture. |
| `PLAYBACK_STATE_LIVE` 3 | On now, with a picture. |
| `PLAYBACK_STATE_ENDED` 4 | Over. |
| `PLAYBACK_STATE_ARCHIVED` 5 | Over, and its recording is a message. |
| `PLAYBACK_STATE_FAILED` 6 | Its stream failed. |
| `PLAYBACK_STATE_CANCELLED` 7 | Called off. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/live_event.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c413a",
  "church_id": "harbor-light",
  "live_event_id": "new-year-9",
  "expected_version": "1",
  "details": {
    "title": "New Every Morning, with Communion",
    "service_name": "9:00 AM Service",
    "kind": "LIVE_EVENT_KIND_SERVICE",
    "audience": "AUDIENCE_EVERYONE",
    "visibility": "VISIBILITY_PUBLIC",
    "scheduled_at": "2027-01-03T14:00:00Z",
    "ends_at": "2027-01-03T15:00:00Z",
    "campus_ids": [
      "downtown"
    ],
    "doors_open_minutes": 15
  }
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.LiveEventService/Update
```

Proto:

```
message UpdateLiveEventRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string live_event_id = 3;
  string expected_version = 4;
  LiveEventDetails details = 5;
}

message UpdateLiveEventResponse {
  LiveEvent live_event = 1;
}
```

Reply:

```
{
  "live_event": {
    "live_event_id": "new-year-9",
    "details": {
      "title": "New Every Morning, with Communion",
      "service_name": "9:00 AM Service",
      "kind": "LIVE_EVENT_KIND_SERVICE",
      "audience": "AUDIENCE_EVERYONE",
      "visibility": "VISIBILITY_PUBLIC",
      "scheduled_at": "2027-01-03T14:00:00Z",
      "ends_at": "2027-01-03T15:00:00Z",
      "campus_ids": [
        "downtown"
      ],
      "doors_open_minutes": 15
    },
    "playback_state": "PLAYBACK_STATE_SCHEDULED",
    "version": "2",
    "created_at": "2026-12-27T20:21:45Z",
    "updated_at": "2026-12-27T20:21:45Z"
  }
}
```
