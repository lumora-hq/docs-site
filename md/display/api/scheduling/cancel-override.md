# CancelOverride

Takes a message down before its time is over.

`gRPC lumora.display.v1.SchedulingService/CancelOverride`

Editor or higher · One request, one reply

## Request

| Field | What it is |
|---|---|
| `id` string, required | The message’s id. |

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
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. Only an administrator can end an emergency message. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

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
  "id": "01943ca4-6fd2-7b83-92c5-0b7e4a1d8f91"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/CancelOverride
```

Proto:

```
message CancelOverrideRequest { string id = 1; }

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
  "created_by": "Sam Ortega",
  "cancelled_at": "2027-01-03T15:25:00Z"
}
```
