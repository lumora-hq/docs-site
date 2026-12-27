# ListSchedules

Lists the schedules, by name.

`gRPC lumora.display.v1.SchedulingService/ListSchedules`

Anyone logged in · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `schedules` list of Schedule | All of them, by name. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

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
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/ListSchedules
```

Proto:

```
message ListSchedulesRequest {}

message ListSchedulesResponse { repeated Schedule schedules = 1; }
```

Reply:

```
{
  "schedules": [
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
  ]
}
```
