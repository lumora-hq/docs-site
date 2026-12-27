# GetManifest

Gives a screen everything it should show, signed.

`gRPC lumora.display.v1.DisplayService/GetManifest`

A paired screen · One request, one reply

**For players.** Send `authorization: Bearer <token>` with the token from [OpenSession](/display/api/enrollment/open-session). A screen reaches only what is its own.

## Request

| Field | What it is |
|---|---|
| `device_id` string, required | The screen’s own id. |
| `known_revision` string | The revision it already has. If that is the latest, the answer has no `manifest`. |

## Reply

| Field | What it is |
|---|---|
| `manifest` Signed | A signed `Manifest`. Absent when the player has the latest, or nothing was published for its group. |
| `revision` string | The latest revision. Empty: none. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | The token has ended. Open another session with [OpenSession](/display/api/enrollment/open-session) and try once more. |
| `PERMISSION_DENIED`  | With the metadata `lumora-reason: device-revoked`, this screen was removed. Clear its content and its key, and pair it again. Without it, change nothing. |
| `NOT_FOUND`  | `device_id` isn’t this screen’s own. |

## Types

### Signed

Bytes and a signature over them. [Write a player](/display/write-a-player#check-what-is-signed) says how to check it.

| Field | What it is |
|---|---|
| `payload` bytes | The message, encoded. Check these bytes before you decode them. |
| `signature` bytes | The Ed25519 signature. |
| `key_id` string | Which of the server’s keys made it. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/display.proto \
  -H "authorization: Bearer $TOKEN" \
  -d '{
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431",
  "known_revision": "01943710-8c2d-7e19-a3b4-52f0e6d17c61"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.DisplayService/GetManifest
```

Proto:

```
message ManifestRequest {
  string device_id = 1;
  string known_revision = 2;
}

message ManifestResponse {
  Signed manifest = 1;
  string revision = 2; // the latest; empty: none
}
```

Reply:

```
{
  "manifest": {
    "payload": "CiQwMTk0M2M5ZS0wNGIxLTdhNTUtOGYyMC1jN2Q5MTNlODZhNzE=",
    "signature": "q0Z7w1yKc5uRj8bXn3mFh6tLpVe2sGd9oAiTzQkWfYr4BxNvCgHlEuDaMPJ1S0O7KIUt5XyRbZq3wLn8cFmDhQ==",
    "key_id": "b52e0c91d47fa638"
  },
  "revision": "01943c9e-04b1-7a55-8f20-c7d913e86a71"
}
```
