# DirectoryService.List

Lists the church’s directories, and gives the address they call.

`gRPC lumora.platform.v1.DirectoryService/List`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |

## Reply

| Field | What it is |
|---|---|
| `directories` list of Directory | The directories, by name. |
| `base_url` string | What a directory calls: “https://watch.harborlight.example/scim/v2/harbor-light”. Empty if this server has no public HTTPS address. |
| `problem` string | Why there is no address, if there is none. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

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

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/directory.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.DirectoryService/List
```

Proto:

```
message ListDirectoriesRequest {
  string church_id = 1;
}

message ListDirectoriesResponse {
  repeated Directory directories = 1;
  string base_url = 2;
  string problem = 3;
}
```

Reply:

```
{
  "directories": [
    {
      "directory_id": "0199f3c0-4d50-7f60-8f41-8192a3b4c501",
      "name": "Entra ID",
      "roles": [
        "ROLE_VIEWER"
      ],
      "enabled": true,
      "version": "1",
      "created_at": "2026-12-27T20:21:46Z",
      "token_made_at": "2026-12-27T20:21:46Z"
    }
  ],
  "base_url": "https://watch.harborlight.example/scim/v2/harbor-light"
}
```
