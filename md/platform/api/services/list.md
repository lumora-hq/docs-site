# LiveEventService.List

Lists the church’s services by start time, all or those at one campus, of one kind or with words in the title. Without `from`, it begins thirty days ago.

`gRPC lumora.platform.v1.LiveEventService/List`

Any role but viewer and publisher · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

**Roles for some campuses.** Someone whose role is limited can change only what belongs to those campuses alone. They can read everything.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `from` timestamp | Those that start at or after this. Not set: from thirty days ago. |
| `to` timestamp | Those that start before this. Not set: no end. |
| `include_cancelled` bool | Whether cancelled ones are listed too. |
| `page_size` int32 | At most 200; 50 when 0. |
| `page_token` string | `next_page_token` of the page before, asked for with the same filters; empty for the first. |
| `campus_id` string | Only those at this campus, alone or among others. Empty: wherever they are. |
| `kind` LiveEventKind | Not set: of every kind. |
| `visibility` Visibility | Not set: whoever may watch. |
| `query` string | Part of the title, in any case: at most 100 characters, on one line. No character stands for others. Empty: whatever the title. |
| `latest_first` bool | Whether the latest comes first. A `page_token` belongs to the order it was given in. |

## Reply

| Field | What it is |
|---|---|
| `live_events` list of LiveEvent | The services, by start time. |
| `next_page_token` string | Empty when there are no more. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### LiveEventKind

What a service is.

| Value | What it means |
|---|---|
| `LIVE_EVENT_KIND_UNSPECIFIED` 0 | Not set: a service. |
| `LIVE_EVENT_KIND_SERVICE` 1 | A service. |
| `LIVE_EVENT_KIND_REBROADCAST` 2 | One that is shown again. |
| `LIVE_EVENT_KIND_SPECIAL` 3 | A special event. |

### Visibility

Who may watch a live event.

| Value | What it means |
|---|---|
| `VISIBILITY_UNSPECIFIED` 0 | Not set. |
| `VISIBILITY_PUBLIC` 1 | Anyone. |
| `VISIBILITY_UNLISTED` 2 | Anyone with the link; never listed. |
| `VISIBILITY_MEMBERS` 3 | Members of the church who are logged in. |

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

### Audience

Whom a service is for. A Kids profile shows only the family ones.

| Value | What it means |
|---|---|
| `AUDIENCE_UNSPECIFIED` 0 | Not set: everyone. |
| `AUDIENCE_EVERYONE` 1 | Everyone. |
| `AUDIENCE_FAMILY` 2 | Families too. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/live_event.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "from": "2027-01-01T00:00:00Z",
  "to": "2027-02-01T00:00:00Z"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.LiveEventService/List
```

Proto:

```
message ListLiveEventsRequest {
  string church_id = 1;
  google.protobuf.Timestamp from = 2;
  google.protobuf.Timestamp to = 3;
  bool include_cancelled = 4;
  int32 page_size = 5;
  string page_token = 6;
  string campus_id = 7;
  LiveEventKind kind = 8;
  Visibility visibility = 9;
  string query = 10;
  bool latest_first = 11;
}

message ListLiveEventsResponse {
  repeated LiveEvent live_events = 1;
  string next_page_token = 2;
}
```

Reply:

```
{
  "live_events": [
    {
      "live_event_id": "new-year-9",
      "details": {
        "title": "New Every Morning",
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
      "version": "1",
      "created_at": "2026-12-27T20:21:45Z",
      "updated_at": "2026-12-27T20:21:45Z"
    }
  ]
}
```
