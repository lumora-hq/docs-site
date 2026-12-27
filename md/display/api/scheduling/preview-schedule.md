# PreviewSchedule

Says what a group’s screens would play over a span of at most 31 days, by the schedules as they are saved now. It leaves out messages and the running service.

`gRPC lumora.display.v1.SchedulingService/PreviewSchedule`

Anyone logged in · One request, one reply

## Request

| Field | What it is |
|---|---|
| `group_id` string, required | The group whose screens you ask about. |
| `from` timestamp, required | When to begin. |
| `until` timestamp, required | When to end, at most 31 days later. |

## Reply

| Field | What it is |
|---|---|
| `spans` list of ScheduleSpan | What plays when, in order and without gaps. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | The span is missing, backwards or longer than 31 days. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

## Types

### ScheduleSpan

A time during which one playlist plays.

| Field | What it is |
|---|---|
| `from` timestamp | When it begins. |
| `until` timestamp | When it ends. |
| `schedule_id` string | The schedule it comes from. Empty: the group’s usual playlist, or the built-in welcome. |
| `playlist_id` string | What plays. Empty: the built-in welcome. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "group_id": "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
  "from": "2027-01-03T06:00:00Z",
  "until": "2027-01-04T06:00:00Z"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/PreviewSchedule
```

Proto:

```
message PreviewScheduleRequest {
  string group_id = 1;
  google.protobuf.Timestamp from = 2;
  google.protobuf.Timestamp until = 3;
}

message PreviewScheduleResponse { repeated ScheduleSpan spans = 1; }
```

Reply:

```
{
  "spans": [
    {
      "from": "2027-01-03T06:00:00Z",
      "until": "2027-01-03T14:00:00Z",
      "playlist_id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e12"
    },
    {
      "from": "2027-01-03T14:00:00Z",
      "until": "2027-01-03T18:45:00Z",
      "schedule_id": "0193f0d1-7e49-7f36-b0aa-6e2d4b9c5321",
      "playlist_id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e11"
    },
    {
      "from": "2027-01-03T18:45:00Z",
      "until": "2027-01-04T06:00:00Z",
      "playlist_id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e12"
    }
  ]
}
```
