# ListOverrides

Lists the messages that are on, newest first.

`gRPC lumora.display.v1.SchedulingService/ListOverrides`

Anyone logged in · One request, one reply

## Request

| Field | What it is |
|---|---|
| `include_ended` bool | Also those that are over. At most 200 in all. |

## Reply

| Field | What it is |
|---|---|
| `overrides` list of Override | Newest first. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

## Types

### Override

A message in place of what screens show, for a while.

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
  "include_ended": false
}' \
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/ListOverrides
```

Proto:

```
message ListOverridesRequest { bool include_ended = 1; }

message ListOverridesResponse { repeated Override overrides = 1; }
```

Reply:

```
{
  "overrides": [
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
  ]
}
```
