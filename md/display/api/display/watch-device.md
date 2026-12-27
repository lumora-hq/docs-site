# WatchDevice

Tells a screen what is new, as it happens. The first messages say where things stand, so after a gap a player only has to call this again.

`gRPC lumora.display.v1.DisplayService/WatchDevice`

A paired screen · One request, a stream of replies

**For players.** Send `authorization: Bearer <token>` with the token from [OpenSession](/display/api/enrollment/open-session). A screen reaches only what is its own.

## Request

| Field | What it is |
|---|---|
| `device_id` string, required | The screen’s own id. |

## Reply

| Field | What it is |
|---|---|
| `latest_revision` string, one of these | There is something to fetch with [GetManifest](/display/api/display/get-manifest). Empty: nothing was published for its group, and the screen goes on with what it has. |
| `overrides` Signed, one of these | A signed `OverrideSet`: every message for this screen. It takes the place of the last. |
| `command` DeviceCommand, one of these | Something to do, once. |
| `keepalive` Keepalive, one of these | Every 15 seconds. After 45 seconds without a word, take the stream as lost. |
| `service` Signed, one of these | A signed `DeviceService`: what is on in the running service. Only for a screen whose group follows one. |
| `server_time` timestamp | The server’s clock when it sent this. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | The token has ended. Open another session with [OpenSession](/display/api/enrollment/open-session) and try once more. |
| `PERMISSION_DENIED`  | With the metadata `lumora-reason: device-revoked`, this screen was removed. Clear its content and its key, and pair it again. Without it, change nothing. |
| `NOT_FOUND`  | `device_id` isn’t this screen’s own. |
| `ABORTED`  | This screen opened newer streams, and the server keeps four. |
| `UNAVAILABLE`  | The server is stopping. Go on playing, and try again after a pause. |

## Types

### Signed

Bytes and a signature over them. [Write a player](/display/write-a-player#check-what-is-signed) says how to check it.

| Field | What it is |
|---|---|
| `payload` bytes | The message, encoded. Check these bytes before you decode them. |
| `signature` bytes | The Ed25519 signature. |
| `key_id` string | Which of the server’s keys made it. |

### DeviceCommand

Something a screen was asked to do.

| Field | What it is |
|---|---|
| `id` string | Its id. A player does the same one only once. |
| `kind` CommandKind | What to do. |
| `expires_at` timestamp | A minute after it was sent. A player never does it later than this. |

### Keepalive

Says that the stream is alive. It has no fields.

### CommandKind

What a screen can be asked to do.

| Value | What it means |
|---|---|
| `COMMAND_KIND_UNSPECIFIED` 0 | Not allowed. |
| `COMMAND_KIND_IDENTIFY` 1 | Shows its name for ten seconds, so you can see which screen it is. |
| `COMMAND_KIND_RELOAD` 2 | Starts its picture again. |
| `COMMAND_KIND_REBOOT` 3 | Restarts its computer. Only for a player with `can_reboot`. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/display.proto \
  -H "authorization: Bearer $TOKEN" \
  -d '{
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.DisplayService/WatchDevice
```

Proto:

```
message WatchRequest {
  string device_id = 1;
}

message DeviceUpdate {
  oneof update {
    string latest_revision = 1;
    Signed overrides = 2; // an OverrideSet
    DeviceCommand command = 3;
    Keepalive keepalive = 4; // every 15 seconds
    Signed service = 6; // a DeviceService. Only for a screen whose published group follows one.
  }
  google.protobuf.Timestamp server_time = 5;
}
```

Reply:

```
{
  "latest_revision": "01943c9e-04b1-7a55-8f20-c7d913e86a71",
  "server_time": "2027-01-03T15:10:00Z"
}
```
