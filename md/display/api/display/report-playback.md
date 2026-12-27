# ReportPlayback

Takes a screen’s word on what it shows and how it is doing.

`gRPC lumora.display.v1.DisplayService/ReportPlayback`

A paired screen · One request, one reply

**For players.** Send `authorization: Bearer <token>` with the token from [OpenSession](/display/api/enrollment/open-session). A screen reaches only what is its own.

## Request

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

## Reply

| Field | What it is |
|---|---|
| `sequence` uint64 | The last report that the server took. |
| `server_time` timestamp | The server’s clock. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | The token has ended. Open another session with [OpenSession](/display/api/enrollment/open-session) and try once more. |
| `PERMISSION_DENIED`  | With the metadata `lumora-reason: device-revoked`, this screen was removed. Clear its content and its key, and pair it again. Without it, change nothing. |
| `NOT_FOUND`  | `device_id` isn’t this screen’s own. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/display.proto \
  -H "authorization: Bearer $TOKEN" \
  -d '{
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431",
  "active_revision": "01943c9e-04b1-7a55-8f20-c7d913e86a71",
  "sequence": "5121",
  "health_state": "ok",
  "free_bytes": "41800000000",
  "now_showing": "Welcome",
  "source": "schedule",
  "display_on": true,
  "client_version": "0.1.0"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.DisplayService/ReportPlayback
```

Proto:

```
message PlaybackReport {
  string device_id = 1;
  string active_revision = 2;
  uint64 sequence = 3; // goes up; one not above the last is ignored
  string health_state = 4; // "ok", "degraded" or "failed"
  uint64 free_bytes = 5;
  string staged_revision = 6; // ready, and not active yet
  string failed_revision = 7; // could not be staged; active content is untouched
  string failure = 8; // why, for people
  uint64 cache_bytes = 9;
  string now_showing = 10; // a layout's name
  string source = 11; // SceneSource's name without its prefix, lower case
  repeated string errors = 12; // playback errors since the last report, at most 20
  bool display_on = 13;
  string client_version = 14;
  int64 clock_offset_ms = 15; // the server's clock less the player's
}

message ReportAck {
  uint64 sequence = 1;
  google.protobuf.Timestamp server_time = 2;
}
```

Reply:

```
{
  "sequence": "5121",
  "server_time": "2027-01-03T15:10:15Z"
}
```
