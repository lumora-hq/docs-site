# ProviderService.SetPasswordSignIn

Turns logging in to this church with a Lumora email and password on or off. Nobody is logged out.

`gRPC lumora.platform.v1.ProviderService/SetPasswordSignIn`

Owner · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `enabled` bool | Whether passwords are taken. |

## Reply

| Field | What it is |
|---|---|
| `enabled` bool | Whether passwords are taken now. |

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
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `NO_WAY_TO_SIGN_IN` FAILED_PRECONDITION | It would leave no owner a way in. An owner must first log in through a provider that stays on, or turn passwords on again. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

Proto:

```
message SetPasswordSignInRequest {
  string idempotency_key = 1;
  string church_id = 2;
  bool enabled = 3;
}

message SetPasswordSignInResponse {
  bool enabled = 1;
}
```
