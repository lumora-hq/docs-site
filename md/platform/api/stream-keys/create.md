# IngestKeyService.Create

Makes a key that Lumora Live streams with.

`gRPC lumora.platform.v1.IngestKeyService/Create`

Owner or administrator · One request, one reply

**Shown once.** The server keeps only a fingerprint of the key. Store it now. If the answer is lost, a retry comes back without it: revoke that key and make another.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `name` string, required | What you call it: “Booth Mac”. 1 to 80 characters, on one line. |
| `live_event_id` string | Limits the key to one service. Empty: any. |
| `may_schedule` bool | Whether it may schedule services from Lumora Live. Never with `live_event_id`. |

## Reply

| Field | What it is |
|---|---|
| `key` IngestKey | The key, as it is now. |
| `secret` string | The key itself (`lumora_live_…`). Shown now and never again; empty on a retry. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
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
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c417a",
  "church_id": "harbor-light",
  "name": "Booth Mac",
  "may_schedule": true
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.IngestKeyService/Create
```

Proto:

```
message CreateIngestKeyRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string name = 3;
  string live_event_id = 4;
  bool may_schedule = 5;
}

message CreateIngestKeyResponse {
  IngestKey key = 1;
  string secret = 2;
}
```

Reply:

```
{
  "key": {
    "key_id": "0199f3bc-3c40-7e5f-9d31-708192a3b401",
    "name": "Booth Mac",
    "hint": "i2eq",
    "may_schedule": true,
    "created_at": "2026-12-27T20:21:46Z"
  },
  "secret": "lumora_live_…"
}
```
