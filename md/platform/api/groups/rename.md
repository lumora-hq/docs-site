# GroupService.Rename

Changes a group’s name.

`gRPC lumora.platform.v1.GroupService/Rename`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `group_id` string, required | The group’s id. |
| `expected_version` string, required | The `version` you read. |
| `name` string, required | Its new name. |

## Reply

| Field | What it is |
|---|---|
| `group` Group | The group, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `ALREADY_EXISTS` ALREADY_EXISTS | Another group has this name. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `VERSION_MOVED` ABORTED | Someone changed it since you read it. Read it again. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `KEPT_BY_DIRECTORY` FAILED_PRECONDITION | A directory keeps this group. Change it there. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Group

A named set of a church’s members.

| Field | What it is |
|---|---|
| `group_id` string | The group’s id. |
| `name` string | “Band”. 1 to 80 characters, one line. |
| `version` string | What Rename names as `expected_version`. |
| `people` int32 | How many members are in it. |
| `apps` int32 | How many apps are given to it. |
| `created_at` timestamp | When it was made. |
| `directory_name` string | The directory that keeps it, if one does. Its name and people are then changed there. |

Proto:

```
message RenameGroupRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string group_id = 3;
  string expected_version = 4;
  string name = 5;
}

message RenameGroupResponse {
  Group group = 1;
}
```
