# OpenSession

Opens a session of 15 minutes for a screen that has signed a challenge.

`gRPC lumora.display.v1.EnrollmentService/OpenSession`

No login needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `device_id` string, required | The screen’s own id. |
| `challenge` bytes, required | As it came from [GetChallenge](/display/api/enrollment/get-challenge). |
| `signature` bytes, required | Over `challenge`, with the context `lumora.display.v1.session`. |
| `capabilities` Capabilities | What the player is now. |

## Reply

| Field | What it is |
|---|---|
| `token` string | Send it as `authorization: Bearer <token>`. |
| `expires_at` timestamp | When the token ends. |
| `server_time` timestamp | The server’s clock, to set yours by. |
| `signing_keys` Signed | A signed `SigningKeySet`: the server’s keys now, signed by one the player already trusts. This is how a key is changed without pairing again. |
| `device_name` string | The screen’s name now. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | The signature isn’t right, or the challenge was used or is older than a minute. Get another. |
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

### Signed

Bytes and a signature over them. [Write a player](/display/write-a-player#check-what-is-signed) says how to check it.

| Field | What it is |
|---|---|
| `payload` bytes | The message, encoded. Check these bytes before you decode them. |
| `signature` bytes | The Ed25519 signature. |
| `key_id` string | Which of the server’s keys made it. |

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
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431",
  "challenge": "uS4m0e8Yw2cVhKq6bTfLr1xNzJp9oGdAi3tEsRkQvHM=",
  "signature": "q0Z7w1yKc5uRj8bXn3mFh6tLpVe2sGd9oAiTzQkWfYr4BxNvCgHlEuDaMPJ1S0O7KIUt5XyRbZq3wLn8cFmDhQ==",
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
  lumora.display.v1.EnrollmentService/OpenSession
```

Proto:

```
message OpenSessionRequest {
  string device_id = 1;
  bytes challenge = 2;
  bytes signature = 3; // context "lumora.display.v1.session", over the challenge
  Capabilities capabilities = 4; // as they are now
}

message OpenSessionResponse {
  string token = 1;
  google.protobuf.Timestamp expires_at = 2; // fifteen minutes
  google.protobuf.Timestamp server_time = 3;
  Signed signing_keys = 4;
  string device_name = 5;
}
```

Reply:

```
{
  "token": "<the token>",
  "expires_at": "2027-01-03T15:24:00Z",
  "server_time": "2027-01-03T15:09:00Z",
  "device_name": "Front doors"
}
```
