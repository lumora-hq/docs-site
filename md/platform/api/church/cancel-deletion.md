# ChurchService.CancelDeletion

Calls off a deletion that hasn’t begun. The church is suspended afterwards only if it was before.

`gRPC lumora.platform.v1.ChurchService/CancelDeletion`

Owner · One request, one reply

**What doesn’t come back.** The logins, stream keys and invitations that ended stay ended.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |

## Reply

| Field | What it is |
|---|---|
| `church` Church | The church, as it is now. |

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
| `NOT_ASKED` FAILED_PRECONDITION | Nobody has asked for the church to be deleted. |
| `DELETION_BEGUN` FAILED_PRECONDITION | It is too late: the church is being deleted. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Church

A church, as those who run it see it.

| Field | What it is |
|---|---|
| `church_id` string | Its id, which never changes. It is in its addresses. |
| `name` string | Its name. |
| `time_zone` string | An IANA time zone name: “America/New_York”. |
| `contact_email` string | Where the church is reached about its server. May be empty. |
| `contact_phone` string | A phone number for the same. May be empty. |
| `status` ChurchStatus | Whether it is at work. |
| `version` string | What an Update names as `expected_version`. |
| `created_at` timestamp | When it was made. |
| `deletion_requested_at` timestamp | When the church’s deletion was asked for, if it has been. |
| `deletes_at` timestamp | When it will be deleted, unless that is called off. |
| `suspended_by` SuspendedBy | Who suspended it, if it is suspended. |

### ChurchStatus

Whether a church is at work.

| Value | What it means |
|---|---|
| `CHURCH_STATUS_UNSPECIFIED` 0 | Not set. |
| `CHURCH_STATUS_ACTIVE` 1 | At work. |
| `CHURCH_STATUS_SUSPENDED` 2 | Suspended. |

### SuspendedBy

Who suspended a church, and so who may turn it on again.

| Value | What it means |
|---|---|
| `SUSPENDED_BY_UNSPECIFIED` 0 | Not set: the church is not suspended. |
| `SUSPENDED_BY_OWNER` 1 | An owner of the church. An owner turns it on again (Resume). |
| `SUSPENDED_BY_OPERATOR` 2 | Whoever runs the server. Only they turn it on again. |

Proto:

```
message CancelChurchDeletionRequest {
  string idempotency_key = 1;
  string church_id = 2;
}

message CancelChurchDeletionResponse {
  Church church = 1;
}
```
