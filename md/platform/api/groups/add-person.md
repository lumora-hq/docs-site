# GroupService.AddPerson

Puts a member in a group.

`gRPC lumora.platform.v1.GroupService/AddPerson`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `group_id` string, required | The group’s id. |
| `user_id` string, required | The person’s id. |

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
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `KEPT_BY_DIRECTORY` FAILED_PRECONDITION | A directory keeps this group. Change it there. |
| `TOO_MANY_PEOPLE` FAILED_PRECONDITION | A group, or an app, takes at most 2,000 people. |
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

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/connected_app.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c407a",
  "church_id": "harbor-light",
  "group_id": "0199f3b4-0a10-7b2c-9c01-5d6e7f809101",
  "user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c02"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.GroupService/AddPerson
```

Proto:

```
message AddGroupPersonRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string group_id = 3;
  string user_id = 4;
}

message AddGroupPersonResponse {
  Group group = 1;
}
```

Reply:

```
{
  "group": {
    "group_id": "0199f3b4-0a10-7b2c-9c01-5d6e7f809101",
    "name": "Band",
    "version": "1",
    "people": 1,
    "created_at": "2026-12-27T20:21:45Z"
  }
}
```
