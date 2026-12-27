# SaveSchedule

Makes a schedule, or changes one.

`gRPC lumora.display.v1.SchedulingService/SaveSchedule`

Editor or higher · One request, one reply

**New, or changed.** With an empty `id` this makes a new one. With an `id` it replaces that one whole, and `revision` must be the one you read. If someone changed it since, the answer is `ABORTED`: read it again and make your change there.

**Nothing on a screen changes yet.** Screens show what was published. Call [PublishLayout](/display/api/display/publish-layout) when it is ready.

## Request

| Field | What it is |
|---|---|
| `schedule` Schedule, required | The whole schedule. |

## Reply

| Field | What it is |
|---|---|
| `id` string | The schedule’s id. Empty: makes a new one. |
| `name` string, required | What people call it, at most 120 characters. |
| `revision` uint64 | Goes up by one at each change. When you change the schedule, send the one you read. |
| `playlist_id` string, required | What it plays. |
| `group_ids` list of string, required | Where it plays. At least one. |
| `rule` ScheduleRule, required | When it plays. |
| `priority` uint32 | 0 to 100. Where two are on at once, the higher wins. |
| `enabled` bool | Whether it plays. A schedule that is off is kept, and not published. |
| `updated_at` timestamp | When it was last changed. The server sets it. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | It has no playlist or group, or its rule can’t be right. |
| `ABORTED`  | Someone changed it since you read it. Read it again and make your change there. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

## Types

### Schedule

A playlist, the groups it plays on, and when.

| Field | What it is |
|---|---|
| `id` string | The schedule’s id. Empty: makes a new one. |
| `name` string, required | What people call it, at most 120 characters. |
| `revision` uint64 | Goes up by one at each change. When you change the schedule, send the one you read. |
| `playlist_id` string, required | What it plays. |
| `group_ids` list of string, required | Where it plays. At least one. |
| `rule` ScheduleRule, required | When it plays. |
| `priority` uint32 | 0 to 100. Where two are on at once, the higher wins. |
| `enabled` bool | Whether it plays. A schedule that is off is kept, and not published. |
| `updated_at` timestamp | When it was last changed. The server sets it. |

### ScheduleRule

When a schedule plays, in each group’s own time zone. [Schedules](/display/schedules) has what happens when the clocks change.

| Field | What it is |
|---|---|
| `start_date` string, required | The first day it may start on, as `2027-01-03`. |
| `end_date` string | The last day it may start on. Empty: it goes on. |
| `weekdays` list of uint32 | The days it starts on. 1 is Monday and 7 is Sunday. Empty: every day. |
| `start_minute` uint32 | Minutes since midnight, 0 to 1439: 480 is 8:00. |
| `end_minute` uint32 | When it ends, not counting that minute. Not after `start_minute`: it ends the next day. The same: a whole day. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "schedule": {
    "name": "Sunday morning",
    "playlist_id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e11",
    "group_ids": [
      "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
      "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
    ],
    "rule": {
      "start_date": "2027-01-03",
      "weekdays": [
        7
      ],
      "start_minute": 480,
      "end_minute": 765
    },
    "priority": 50,
    "enabled": true
  }
}' \
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/SaveSchedule
```

Proto:

```
message SaveScheduleRequest { Schedule schedule = 1; }

message Schedule {
  string id = 1;
  string name = 2;
  uint64 revision = 3;
  string playlist_id = 4;
  repeated string group_ids = 5;
  ScheduleRule rule = 6;
  uint32 priority = 7; // 0 to 100, the higher wins
  bool enabled = 8;
  google.protobuf.Timestamp updated_at = 9;
}
```

Reply:

```
{
  "id": "0193f0d1-7e49-7f36-b0aa-6e2d4b9c5321",
  "name": "Sunday morning",
  "revision": "1",
  "playlist_id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e11",
  "group_ids": [
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
  ],
  "rule": {
    "start_date": "2027-01-03",
    "weekdays": [
      7
    ],
    "start_minute": 480,
    "end_minute": 765
  },
  "priority": 50,
  "enabled": true,
  "updated_at": "2026-12-29T16:31:00Z"
}
```
