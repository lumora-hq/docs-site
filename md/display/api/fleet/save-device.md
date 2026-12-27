# SaveDevice

Changes a screen’s name or its group. In another group, it shows what that group shows as soon as it has it.

`gRPC lumora.display.v1.FleetService/SaveDevice`

Administrator · One request, one reply

## Request

| Field | What it is |
|---|---|
| `id` string, required | The screen’s id. |
| `revision` uint64, required | The `revision` you read. |
| `name` string, required | Its name, at most 120 characters. |
| `group_id` string, required | The group it is in. |

## Reply

| Field | What it is |
|---|---|
| `id` string | The screen’s id. |
| `name` string | What people call it. |
| `revision` uint64 | Goes up by one at each change of its name or group. Send it with [SaveDevice](/display/api/fleet/save-device). |
| `group_id` string | The group it is in. |
| `capabilities` Capabilities | What the player said of itself when it last connected. |
| `state` DeviceState | How far it is with what was published. |
| `online` bool | Whether the server heard from it in the last 45 seconds. |
| `last_seen_at` timestamp | When the server last heard from it. |
| `target_revision` string | What it should show. Empty: nothing was published to it. |
| `report` PlaybackReport | What it last said of itself. Absent: nothing yet. |
| `enrolled_at` timestamp | When it was added. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | The name is missing or too long, or there is no such group. |
| `ABORTED`  | Someone changed it since you read it. Read it again and make your change there. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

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

### DeviceState

How far a screen is with what was published.

| Value | What it means |
|---|---|
| `DEVICE_STATE_UNSPECIFIED` 0 | Never used. |
| `DEVICE_STATE_ENROLLED` 1 | Nothing was published to it yet. |
| `DEVICE_STATE_STAGING` 2 | It is getting what it needs. |
| `DEVICE_STATE_READY` 3 | It has everything, and waits for the time to change. |
| `DEVICE_STATE_ACTIVE` 4 | It shows what it should. |
| `DEVICE_STATE_DEGRADED` 5 | It plays, but something is wrong. `report` says what. |

### PlaybackReport

What a screen says of itself.

| Field | What it is |
|---|---|
| `device_id` string, required | The screen’s own id. |
| `active_revision` string | What it shows. |
| `sequence` uint64, required | Goes up with each report. One that isn’t above the last is ignored. |
| `health_state` string | `ok`, `degraded` or `failed`. |
| `free_bytes` uint64 | How much room is left for content. |
| `staged_revision` string | What it has ready, and doesn’t show yet. |
| `failed_revision` string | What it could not get ready. What it shows is untouched. |
| `failure` string | Why, in words for people. |
| `cache_bytes` uint64 | How much room its content takes. |
| `now_showing` string | The name of the layout that is on. |
| `source` string | Why that is on: `pairing`, `fallback` (the built-in welcome), `default` (the usual playlist), `schedule`, `service`, `operator` or `emergency`. |
| `errors` list of string | What went wrong since the last report, at most 20. |
| `display_on` bool | Whether the picture can be seen. |
| `client_version` string | The player’s version. |
| `clock_offset_ms` int64 | The server’s clock less the player’s. |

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
  "id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431",
  "revision": "1",
  "name": "Front doors",
  "group_id": "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.FleetService/SaveDevice
```

Proto:

```
message SaveDeviceRequest {
  string id = 1;
  uint64 revision = 2;
  string name = 3;
  string group_id = 4;
}

message Device {
  string id = 1;
  string name = 2;
  uint64 revision = 3;
  string group_id = 4;
  Capabilities capabilities = 5;
  DeviceState state = 6;
  bool online = 7; // heard from in the last 45 seconds
  google.protobuf.Timestamp last_seen_at = 8;
  string target_revision = 9; // what it should show
  PlaybackReport report = 10; // the last; absent: none yet
  google.protobuf.Timestamp enrolled_at = 11;
}
```
