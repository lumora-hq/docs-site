# ProvisioningService.Retry

Tries one person or group again now.

`gRPC lumora.platform.v1.ProvisioningService/Retry`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `app_id` string, required | The app’s id. |
| `user_id` string, one of these | A person. |
| `group_id` string, one of these | A group. |

## Reply

It has no fields.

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
| `PROVISIONING_OFF` FAILED_PRECONDITION | It is turned off for this app. |
| `RATE_LIMITED` RESOURCE_EXHAUSTED | 300 an hour. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

Proto:

```
message RetryProvisioningRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string app_id = 3;
  oneof of {
    string user_id = 4;
    string group_id = 5;
  }
}

message RetryProvisioningResponse {}
```
