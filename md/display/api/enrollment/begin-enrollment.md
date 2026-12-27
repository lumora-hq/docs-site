# BeginEnrollment

Asks to become one of the church’s screens. The answer has the code to show.

`gRPC lumora.display.v1.EnrollmentService/BeginEnrollment`

No login needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `public_key` bytes, required | The public half of the player’s own Ed25519 key, 32 bytes. |
| `capabilities` Capabilities | What the player is. The person who approves sees it. |

## Reply

| Field | What it is |
|---|---|
| `enrollment_id` string | For [GetEnrollment](/display/api/enrollment/get-enrollment). |
| `code` string | Six letters and numbers to show large on the screen. There is no 0, 1, I, L, O or U in it. |
| `expires_at` timestamp | When the code ends, ten minutes from now. |
| `challenge` bytes | The bytes to sign for GetEnrollment. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `INVALID_ARGUMENT`  | `public_key` isn’t an Ed25519 key of 32 bytes. |
| `UNAVAILABLE`  | The server hasn’t been set up yet. Try again later. |
| `RESOURCE_EXHAUSTED`  | More than 60 tries in 15 minutes from this address, or 200 screens are waiting. |
| `PERMISSION_DENIED`  | With the metadata `lumora-reason: device-revoked`, this screen was removed. Clear its content and its key, and pair it again. Without it, change nothing. |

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
  -import-path proto -proto lumora/display/v1/enrollment.proto \
  -d '{
  "public_key": "2Y3nZ1t7oJf0cQm8vH5rLkXw4uBsEa9iTgOqPdRyNjM=",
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
  }
}' \
  127.0.0.1:8490 \
  lumora.display.v1.EnrollmentService/BeginEnrollment
```

Proto:

```
message BeginEnrollmentRequest {
  bytes public_key = 1; // Ed25519, 32 bytes
  Capabilities capabilities = 2;
}

message BeginEnrollmentResponse {
  string enrollment_id = 1;
  string code = 2; // six of 23456789ABCDEFGHJKMNPQRSTVWXYZ
  google.protobuf.Timestamp expires_at = 3; // ten minutes
  bytes challenge = 4;
}
```

Reply:

```
{
  "enrollment_id": "01943c80-17e6-7d4f-86a9-b45c02f7e3d1",
  "code": "H7K3QX",
  "expires_at": "2026-12-01T18:12:00Z",
  "challenge": "uS4m0e8Yw2cVhKq6bTfLr1xNzJp9oGdAi3tEsRkQvHM="
}
```
