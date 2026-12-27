# DirectoryService.Update

Changes a directory’s name, what its people are invited as, and whether it is on. One that is off is refused, and its people and groups stay.

`gRPC lumora.platform.v1.DirectoryService/Update`

Owner or administrator · One request, one reply

**Send all of them.** What you send replaces what was there. Read it, change what you want, and send everything back.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `directory_id` string, required | The directory’s id. |
| `expected_version` string | The `version` the change was based on. |
| `name` string, required | Its name. |
| `roles` list of Role, required | What the people it names from now on are invited as. |
| `enabled` bool | Whether it is on. |

## Reply

| Field | What it is |
|---|---|
| `directory` Directory | The directory, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `ALREADY_EXISTS` ALREADY_EXISTS | Another directory has this name. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `VERSION_MOVED` ABORTED | Someone changed it since you read it. Read it again. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Role

What someone may do at a church.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Not set. |
| `ROLE_OWNER` 1 | Everything, and chooses the other owners. |
| `ROLE_ADMINISTRATOR` 2 | Runs the church: people, campuses, logging in and stream keys. Also everything the roles below do. |
| `ROLE_MEDIA_MANAGER` 3 | Looks after messages, series and services. |
| `ROLE_PRODUCER` 4 | Schedules, starts and ends services. |
| `ROLE_OPERATOR` 5 | Starts and ends services on the day. |
| `ROLE_PUBLISHER` 6 | Publishes messages, and takes them down. |
| `ROLE_VIEWER` 7 | Logs in to watch. Enough for someone with no work here. |

### Directory

A directory that is connected.

| Field | What it is |
|---|---|
| `directory_id` string | The directory’s id. |
| `name` string | “Entra ID”. 1 to 80 characters, one line. |
| `roles` list of Role | What the people it names are invited as, for the whole church. At least one, and never owner. |
| `enabled` bool | Whether it is on. |
| `version` string | What Update names as `expected_version`. |
| `created_at` timestamp | When it was made. |
| `token_made_at` timestamp | When its token was made. |
| `last_used_at` timestamp | When it last called. Not set for one that never has. |
| `people` int32 | How many people it has named and not turned off. |
| `groups` int32 | How many groups it keeps. |
| `unmatched_people` int32 | How many of its people have the address of a member who hasn’t confirmed it. [ListPeople](/platform/api/directories/list-people) says who. |

Proto:

```
message UpdateDirectoryRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string directory_id = 3;
  string expected_version = 4;
  string name = 5;
  repeated Role roles = 6;
  bool enabled = 7;
}

message UpdateDirectoryResponse {
  Directory directory = 1;
}
```
