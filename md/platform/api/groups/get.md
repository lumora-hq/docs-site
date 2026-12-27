# GroupService.Get

Reads one group, with its people and the apps given to it.

`gRPC lumora.platform.v1.GroupService/Get`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `group_id` string, required | The group’s id. |

## Reply

| Field | What it is |
|---|---|
| `group` Group | The group, as it is now. |
| `people` list of ConnectedAppPerson | By name. |
| `apps` list of GroupApp | By name. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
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

### ConnectedAppPerson

A member an app is given to by themselves.

| Field | What it is |
|---|---|
| `user_id` string | The person’s id. |
| `name` string | What they are called. |
| `email` string | Their email address. |
| `subject` string | Their id at the church’s apps, for a SAML app that must be told it beforehand. Only in `ConnectedAppService.Get`. |

### GroupApp

An app that is given to a group.

| Field | What it is |
|---|---|
| `app_id` string | The app’s id. |
| `name` string | Its name. |
| `enabled` bool | Whether it is on. |

Proto:

```
message GetGroupRequest {
  string church_id = 1;
  string group_id = 2;
}

message GetGroupResponse {
  Group group = 1;
  repeated ConnectedAppPerson people = 2;
  repeated GroupApp apps = 3;
}
```
