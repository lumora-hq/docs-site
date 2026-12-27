# FindEnrollment

Says which screen shows this code, so that a person can see that it is the right one.

`gRPC lumora.display.v1.FleetService/FindEnrollment`

Administrator · One request, one reply

## Request

| Field | What it is |
|---|---|
| `code` string, required | The six letters and numbers on the screen. |

## Reply

| Field | What it is |
|---|---|
| `code` string | Its code. |
| `capabilities` Capabilities | What it says of itself. Show it to the person who approves. |
| `expires_at` timestamp | When the code ends. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `NOT_FOUND`  | No screen shows this code now. Codes last 10 minutes. |
| `RESOURCE_EXHAUSTED`  | 20 wrong codes in 15 minutes. Wait. |

## Types

### Capabilities

What a player is and what it can do.

| Field | What it is |
|---|---|
| `kind` PlayerKind | What kind of player. |
| `client_version` string | Its version, as `0.1.0`. |
| `platform` string | What it runs on, in words for people, as “Linux aarch64”. |
| `width` uint32 | The screen’s width in pixels. |
| `height` uint32 | The screen’s height in pixels. |
| `can_reboot` bool | Whether it can restart its computer when asked. |
| `video_mimes` list of string | The kinds of video it plays, as `video/mp4`. |

### PlayerKind

What kind of player it is.

| Value | What it means |
|---|---|
| `PLAYER_KIND_UNSPECIFIED` 0 | It didn’t say. |
| `PLAYER_KIND_LINUX` 1 | The player program, on Linux or in the Mac app. It keeps its content and starts again by itself. |
| `PLAYER_KIND_BROWSER` 2 | A page in a web browser. The browser may forget what it stored, and nothing opens it again if it closes. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "code": "H7K3QX"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.FleetService/FindEnrollment
```

Proto:

```
message FindEnrollmentRequest { string code = 1; }

message PendingEnrollment {
  string code = 1;
  Capabilities capabilities = 2;
  google.protobuf.Timestamp expires_at = 3;
}
```

Reply:

```
{
  "code": "H7K3QX",
  "capabilities": {
    "kind": "PLAYER_KIND_LINUX",
    "client_version": "0.1.0",
    "platform": "Linux aarch64",
    "width": 1920,
    "height": 1080,
    "can_reboot": true,
    "video_mimes": [
      "video/mp4"
    ]
  },
  "expires_at": "2026-12-01T18:12:00Z"
}
```
