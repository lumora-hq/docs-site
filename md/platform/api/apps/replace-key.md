# ConnectedAppService.ReplaceKey

Gives the church another signing key. The new one is published at once and signs a day later. The old one stays published for a day after that, so no app is without the right one.

`gRPC lumora.platform.v1.ConnectedAppService/ReplaceKey`

Owner or administrator · One request, one reply

**`at_once` interrupts logins.** Use it only if somebody else may have the key. An app that keeps the published keys for a while refuses logins until it reads them again.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `at_once` bool | Use the new key now, and withdraw the old one now. |

## Reply

| Field | What it is |
|---|---|
| `keys` list of IssuerKey | As GetIssuer has them. |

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
| `KEY_REPLACEMENT_UNDER_WAY` FAILED_PRECONDITION | A new key is on its way in already. Wait, or set `at_once`. |
| `NO_ISSUER` FAILED_PRECONDITION | There is no key yet: the first app makes it. |
| `RATE_LIMITED` RESOURCE_EXHAUSTED | Ten an hour. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### IssuerKey

One of the church’s signing keys, without its private half.

| Field | What it is |
|---|---|
| `key_id` string | The key’s id. |
| `state` IssuerKeyState | Where it stands. |
| `created_at` timestamp | When it was made. |
| `signs_from` timestamp | When it begins to sign. |
| `published_until` timestamp | When it is not published any more. Not set for the newest. |

### IssuerKeyState

Where a signing key is in its life.

| Value | What it means |
|---|---|
| `ISSUER_KEY_STATE_UNSPECIFIED` 0 |  |
| `ISSUER_KEY_STATE_NEXT` 1 | Published, and signs later. |
| `ISSUER_KEY_STATE_SIGNING` 2 | It signs. |
| `ISSUER_KEY_STATE_LEAVING` 3 | Still published, for what it signed. |

Proto:

```
message ReplaceIssuerKeyRequest {
  string idempotency_key = 1;
  string church_id = 2;
  bool at_once = 3;
}

message ReplaceIssuerKeyResponse {
  repeated IssuerKey keys = 1;
}
```
