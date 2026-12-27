# ChurchService.RequestDeletion

Asks for the church and everything in it to be deleted, after a waiting time.

`gRPC lumora.platform.v1.ChurchService/RequestDeletion`

Owner · One request, one reply

**It can’t be undone once it begins.** The answer says when that is: 30 days from now, unless whoever runs the server chose otherwise. Until then an owner can [call it off](/platform/api/church/cancel-deletion).

**A recent second step.** The owner must have passed a second step with this login in the last 15 minutes. A token from `lumora-admin token` can’t make this call.

**What happens at once.** The church is suspended. Every other login, every stream key and every open invitation ends. Its owners and administrators get an email.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `confirm_church_id` string, required | The church’s id again, as the owner typed it. |

## Reply

| Field | What it is |
|---|---|
| `requested_at` timestamp | When the request was first made. Asking again does not move it. |
| `requested_by_user_id` string | Who asked first: a person’s id, or `lumora-admin` for whoever runs the server. |
| `deletes_at` timestamp | When the church will be deleted: the job that does it starts within minutes of this. |
| `apps_with_accounts` list of AppWithAccounts | The connected apps where people still have accounts that Lumora keeps. Deleting the church doesn’t close them. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Pass a second step now: the last one was more than 15 minutes ago. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### AppWithAccounts

A connected app where a church’s people have accounts.

| Field | What it is |
|---|---|
| `app_id` string | The app’s id. |
| `app_name` string | The app’s name. |
| `accounts` int32 | How many are open, or may be: one whose making the app never answered too. |
| `closes_when_disabled` bool | Whether Lumora closes them when you [turn the app off](/platform/api/apps/disable), which works while the church waits. If not, close them in the app. |

Proto:

```
message RequestChurchDeletionRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string confirm_church_id = 3;
}

message RequestChurchDeletionResponse {
  google.protobuf.Timestamp requested_at = 1;
  string requested_by_user_id = 2;
  google.protobuf.Timestamp deletes_at = 3;
  repeated AppWithAccounts apps_with_accounts = 4;
}
```
