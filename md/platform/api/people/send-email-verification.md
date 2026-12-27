# PeopleService.SendEmailVerification

Sends you a link that confirms your account’s email address. It works once, for an hour, and replaces any sent before. If the address is confirmed already, nothing is sent.

`gRPC lumora.platform.v1.PeopleService/SendEmailVerification`

Any member · One request, one reply

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string | The church your token is for. |

## Reply

| Field | What it is |
|---|---|
| `email` string | The account’s address. |
| `verified_at` timestamp | When it was confirmed. Not set if it hasn’t been: a link was sent. |
| `expires_at` timestamp | When the link that was sent stops working. Absent if none was. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `NO_EMAIL` FAILED_PRECONDITION | The account has no email address. |
| `NO_PUBLIC_URL` FAILED_PRECONDITION | The server doesn’t know its public address, so it can’t make a link. |
| `RATE_LIMITED` RESOURCE_EXHAUSTED | Five an hour. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

Proto:

```
message SendEmailVerificationRequest {
  string idempotency_key = 1;
  string church_id = 2;
}

message SendEmailVerificationResponse {
  string email = 1;
  google.protobuf.Timestamp verified_at = 2;
  google.protobuf.Timestamp expires_at = 3;
}
```
