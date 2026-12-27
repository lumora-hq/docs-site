# StartOverride

Puts a message up on some screens, in place of what they show, for a while.

`gRPC lumora.display.v1.SchedulingService/StartOverride`

Editor or higher · One request, one reply

**This does not replace an alarm.** Screens may be off, offline or out of sight. Never use this in place of the alarms, sirens or exit signs that the law requires. In danger, call the emergency services first.

**It is sent at once.** A message needs no publishing. Each screen takes it down by itself when its time is over, even without a network.

## Request

| Field | What it is |
|---|---|
| `request_id` string, required | A UUID that you make up for this one. Sending the same one again gives the first answer and does nothing twice, so it is safe to retry. |
| `kind` OverrideKind, required | A message, or an emergency message. |
| `group_ids` list of string | The groups whose screens show it. Name at least one group or one screen. |
| `device_ids` list of string | Single screens that show it. |
| `message` OverrideMessage, required | What it says. |
| `reason` string | Why, for whoever looks back later. It is never on a screen. At most 500 characters. |
| `duration_seconds` uint32, required | How long it stays, from 60 (a minute) to 86400 (a day). |

## Reply

| Field | What it is |
|---|---|
| `id` string | Its id. |
| `kind` OverrideKind | A message, or an emergency message. |
| `group_ids` list of string | The groups whose screens show it. |
| `device_ids` list of string | Single screens that show it. |
| `message` OverrideMessage | What it says. |
| `reason` string | Why. It is never on a screen. |
| `starts_at` timestamp | When it went up. |
| `expires_at` timestamp | When it goes away by itself. |
| `cancelled_at` timestamp | When someone took it down. Absent: nobody did. |
| `created_by` string | Who put it up. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. Only an administrator can start an emergency message. |
| `INVALID_ARGUMENT`  | It has no words, no screens, or a time out of range. |

## Types

### OverrideKind

How much a message takes the place of.

| Value | What it means |
|---|---|
| `OVERRIDE_KIND_UNSPECIFIED` 0 | Not allowed. |
| `OVERRIDE_KIND_OPERATOR` 1 | A message, over everything but an emergency. |
| `OVERRIDE_KIND_EMERGENCY` 2 | An emergency message, over everything. Only an administrator can start or end one. |

### OverrideMessage

Words alone, so a screen needs no download to show them. It needs a title, a body or both.

| Field | What it is |
|---|---|
| `title` string | The large words, at most 120 characters. |
| `body` string | The rest, at most 500 characters. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "request_id": "4d6f7a10-93c8-4b2e-8a57-e0c1b5d29f38",
  "kind": "OVERRIDE_KIND_OPERATOR",
  "group_ids": [
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
  ],
  "message": {
    "title": "Please use the side doors",
    "body": "The front steps are wet."
  },
  "reason": "Rain",
  "duration_seconds": 1800
}' \
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/StartOverride
```

Proto:

```
message StartOverrideRequest {
  string request_id = 1;
  OverrideKind kind = 2;
  repeated string group_ids = 3;
  repeated string device_ids = 4;
  OverrideMessage message = 5;
  string reason = 6;
  uint32 duration_seconds = 7; // 60 to 86400
}

message Override {
  string id = 1;
  OverrideKind kind = 2;
  repeated string group_ids = 3; // at least one of these two
  repeated string device_ids = 4;
  OverrideMessage message = 5;
  string reason = 6; // for the audit; not on the screen
  google.protobuf.Timestamp starts_at = 7;
  google.protobuf.Timestamp expires_at = 8; // always there
  google.protobuf.Timestamp cancelled_at = 9;
  string created_by = 10;
}
```

Reply:

```
{
  "id": "01943ca4-6fd2-7b83-92c5-0b7e4a1d8f91",
  "kind": "OVERRIDE_KIND_OPERATOR",
  "group_ids": [
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
  ],
  "message": {
    "title": "Please use the side doors",
    "body": "The front steps are wet."
  },
  "reason": "Rain",
  "starts_at": "2027-01-03T15:10:00Z",
  "expires_at": "2027-01-03T15:40:00Z",
  "created_by": "Sam Ortega"
}
```
