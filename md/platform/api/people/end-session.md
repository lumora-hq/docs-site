# PeopleService.EndSession

Logs one device or tool out. Its token stops working at once. Anyone may end their own.

`gRPC lumora.platform.v1.PeopleService/EndSession`

Any member · One request, one reply

**Someone else’s.** Owners and administrators may end any member’s, once they have passed a second step.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `session_id` string, required | The login’s id. |

## Reply

It has no fields.

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | It is someone else’s, and their role doesn’t allow that. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

Proto:

```
message EndSessionRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string session_id = 3;
}

message EndSessionResponse {}
```
