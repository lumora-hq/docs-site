# ExportService.Request

Asks for a copy of everything that is the church’s own. It answers at once, and the server makes it in the background.

`gRPC lumora.platform.v1.ExportService/Request`

Owner · One request, one reply

**It holds everyone’s details.** An export has the names and email addresses of everyone in the church. Its owners and administrators are told by email that one was made.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `include_watch_history` bool | Watch history is personal, and is left out unless it is asked for here. |

## Reply

| Field | What it is |
|---|---|
| `export` Export | The export, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `TOO_MANY_EXPORTS` FAILED_PRECONDITION | A church keeps two at a time. Delete one, or wait until it runs out. |
| `RATE_LIMITED` RESOURCE_EXHAUSTED | Ten an hour. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Export

One export of a church.

| Field | What it is |
|---|---|
| `export_id` string | The export’s id. |
| `state` ExportState | Where it has got to. |
| `progress` float | From 0 to 1: how far it has got. |
| `progress_note` string | What is being done, for a person: “Checking the recordings”. |
| `error` string | Why it failed, for a person. |
| `includes_watch_history` bool | Whether it holds what each person watched and what they keep at the church. |
| `requested_by_user_id` string | Who asked for it. |
| `requested_at` timestamp | When it was asked for. |
| `ready_at` timestamp | When it was ready. |
| `expires_at` timestamp | When a finished one is removed. |
| `removed_at` timestamp | When it was removed. |
| `archive_bytes` int64 | The archive’s size in bytes: settings, data, captions and pictures. |
| `archive_sha256` string | Its SHA-256, in hex. |
| `media_files` int64 | The recordings and clips, which are downloaded one by one beside it. |
| `media_bytes` int64 | How large those are together, in bytes. |
| `operation_id` string | The id of the work that makes it. |

### ExportState

Where an export has got to.

| Value | What it means |
|---|---|
| `EXPORT_STATE_UNSPECIFIED` 0 | Not set. |
| `EXPORT_STATE_WAITING` 1 | Waiting for its turn, or to be tried again after the failure in `error`. |
| `EXPORT_STATE_MAKING` 2 | Being made: see `progress`. |
| `EXPORT_STATE_READY` 3 | To be downloaded, until `expires_at`. |
| `EXPORT_STATE_FAILED` 4 | It could not be made: see `error`. |
| `EXPORT_STATE_REMOVED` 5 | Deleted, or run out. This record is all that is left of it. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/export.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c426a",
  "church_id": "harbor-light"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ExportService/Request
```

Proto:

```
message RequestExportRequest {
  string idempotency_key = 1;
  string church_id = 2;
  bool include_watch_history = 3;
}

message RequestExportResponse {
  Export export = 1;
}
```

Reply:

```
{
  "export": {
    "export_id": "0199f3c4-5e60-7071-9051-92a3b4c5d601",
    "state": "EXPORT_STATE_WAITING",
    "requested_by_user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c01",
    "requested_at": "2026-12-27T20:23:25Z"
  }
}
```
