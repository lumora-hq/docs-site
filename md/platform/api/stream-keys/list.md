# IngestKeyService.List

Lists the church’s stream keys, newest first, revoked ones too. It never shows a key itself.

`gRPC lumora.platform.v1.IngestKeyService/List`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |

## Reply

| Field | What it is |
|---|---|
| `keys` list of IngestKey | At most 500. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### IngestKey

A key as it is listed.

| Field | What it is |
|---|---|
| `key_id` string | The key’s id. |
| `name` string | “Booth Mac”. |
| `hint` string | The key’s last four characters, to tell keys apart. |
| `live_event_id` string | The one service it may stream to, if it is limited to one. |
| `may_schedule` bool | Whether it may schedule services from Lumora Live. |
| `created_at` timestamp | When it was made. |
| `last_used_at` timestamp | When it was last used. |
| `revoked_at` timestamp | When it was revoked. Not set for one that works. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/ingest_key.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.IngestKeyService/List
```

Proto:

```
message ListIngestKeysRequest {
  string church_id = 1;
}

message ListIngestKeysResponse {
  repeated IngestKey keys = 1;
}
```

Reply:

```
{
  "keys": [
    {
      "key_id": "0199f3bc-3c40-7e5f-9d31-708192a3b401",
      "name": "Booth Mac",
      "hint": "i2eq",
      "may_schedule": true,
      "created_at": "2026-12-27T20:21:46Z"
    }
  ]
}
```
