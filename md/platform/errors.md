# Errors

What an error looks like in the Admin API and in the directory API, and what each reason means.

## Admin API

An error has a gRPC code, a sentence for a person, and details for your program in `grpc-status-details-bin`. Most gRPC libraries read those for you. They are the standard ones of `google.rpc`:

| Detail | What it says |
|---|---|
| `ErrorInfo` | Always there. `domain` is `lumora.platform.v1`, or `lumora.plan.v1` for plans, and `reason` is one of those below |
| `BadRequest` | Which field is at fault: `email`, `roles[1]`, `details.time_zone` |
| `PreconditionFailure` | The kind, in `type`, when the reason is `FAILED_PRECONDITION`: `LAST_OWNER`, `TOO_EARLY`. Each call’s page lists its own |
| `ResourceInfo` | What wasn’t found |

| Reason | Its code, and what it means |
|---|---|
| `SIGN_IN_REFUSED` | `UNAUTHENTICATED`. There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` | `PERMISSION_DENIED`. The person’s roles don’t allow it, or only for some campuses. |
| `SECOND_STEP_REQUIRED` | `PERMISSION_DENIED`. Their roles allow it, once they pass a second step. |
| `OWN_SIGN_IN_REQUIRED` | `PERMISSION_DENIED`. It needs a login with the account’s own password or passkey. |
| `REGISTRATION_OFF` | `PERMISSION_DENIED`. This server doesn’t create churches over the network. |
| `NOT_FOUND` | `NOT_FOUND`. There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` | `INVALID_ARGUMENT`. A field is missing or isn’t as it should be. |
| `SECRET_REFUSED` | `INVALID_ARGUMENT`. You sent a secret that isn’t taken over the network. |
| `ALREADY_EXISTS` | `ALREADY_EXISTS`. The id or name is taken. |
| `IDEMPOTENCY_KEY_REUSED` | `ALREADY_EXISTS`. The key was used before, with other fields. |
| `VERSION_MOVED` | `ABORTED`. Someone changed it since you read it. Read it again. |
| `FAILED_PRECONDITION` | `FAILED_PRECONDITION`. It can’t be done in the state things are in. |
| `CHURCH_SUSPENDED` | `FAILED_PRECONDITION`. The church is suspended, and can’t do this now. |
| `SUSPENDED_BY_OPERATOR` | `FAILED_PRECONDITION`. Whoever runs the server suspended it, and only they turn it on again. |
| `OWNS_SUSPENDED_CHURCH` | `FAILED_PRECONDITION`. You own a church that whoever runs the server suspended, so you can’t make another. |
| `EMAIL_NOT_VERIFIED` | `FAILED_PRECONDITION`. Your account’s email address isn’t confirmed. |
| `NOTHING_CHANGED` | `FAILED_PRECONDITION`. The plan is as it was last published, so there is nothing to publish. |
| `PEOPLE_AFFECTED` | `FAILED_PRECONDITION`. A change to a plan named a number of people to write to. Send 0: plans have no people yet. |
| `RATE_LIMITED` | `RESOURCE_EXHAUSTED`. Too many calls. Wait and try again. |
| `REGISTRATIONS_FULL` | `RESOURCE_EXHAUSTED`. The server has made as many churches as it makes in a day. |
| `UNAVAILABLE` | `UNAVAILABLE`. The server can’t answer now. Try again in a moment. |
| `INTERNAL` | `INTERNAL`. Something went wrong on the server. |

After `UNAVAILABLE`, or when an answer is lost, send the same call with the same `idempotency_key`. Nothing is done twice.

## Directory API

SCIM has its own shape. `detail` is for a person, and `scimType`, where there is one, is for a program:

```json
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:Error"],
  "status": "409",
  "scimType": "uniqueness",
  "detail": "This directory has named someone else with this userName."
}
```

| Status | What it means |
|---|---|
| 400 | It can’t be read, or names something that can’t be. `scimType` says which. |
| 401 | The token is missing, wrong or replaced, or the directory is turned off. The answer is the same for all of these. |
| 403 | It would take out an owner, the church is suspended, or there are more people or groups than there may be. |
| 404 | This directory has nothing with that id. |
| 409 | The name or address is taken. |
| 413 | The body is larger than 1 MiB. |
| 415 | The body isn’t `application/scim+json` or `application/json`. |
| 429 | Too many requests. Wait as long as `Retry-After` says. |
| 503 | The server can’t answer now. Try again. |
