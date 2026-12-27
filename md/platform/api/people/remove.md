# PeopleService.Remove

Takes a member out of the church at once: their roles, their logins here, and the open invitations they made. Their account stays, for the other churches they belong to.

`gRPC lumora.platform.v1.PeopleService/Remove`

Owner or administrator · One request, one reply

**Owners and owners.** Only an owner may remove an owner, and never the last one.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `user_id` string, required | The person’s id. |

## Reply

| Field | What it is |
|---|---|
| `sessions_ended` int32 | How many of their sessions at the church were ended. |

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
| `LAST_OWNER` FAILED_PRECONDITION | They are the church’s only owner. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/people.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c405a",
  "church_id": "harbor-light",
  "user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c03"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.PeopleService/Remove
```

Proto:

```
message RemovePersonRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string user_id = 3;
}

message RemovePersonResponse {
  int32 sessions_ended = 1;
}
```

Reply:

```
{
  "sessions_ended": 2
}
```
