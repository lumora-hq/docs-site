# PeopleService.Get

Reads one member: their roles, and whether they have a second step.

`gRPC lumora.platform.v1.PeopleService/Get`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `user_id` string, required | The person’s id. |

## Reply

| Field | What it is |
|---|---|
| `member` Member | The member, as they are now. |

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

### Member

Someone with at least one role at the church.

| Field | What it is |
|---|---|
| `user_id` string | The person’s id. |
| `display_name` string | What they are called: “Pat”. |
| `full_name` string | Their full name. |
| `email` string | Empty when the church knows none for them. |
| `roles` list of Role | Their roles. |
| `version` string | What SetRoles names as `expected_version`. It changes whenever their roles or limits do. |
| `member_since` timestamp | When they first had a role at the church. |
| `limits` list of CampusLimit | Which of `roles` are for some campuses only. A role that is not here is for the whole church. |
| `has_second_step` bool, one of these | Whether they have a second step that counts here. Without one, their staff roles don’t count yet. Only `List` and `Get` say so. |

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

### CampusLimit

Limits one role to some campuses. Its holder changes only what belongs to those campuses alone, and reads everything. Any role but owner, administrator and viewer can be limited.

| Field | What it is |
|---|---|
| `role` Role | One of the roles beside it. |
| `campus_ids` list of string | At least one, each one of the church’s campuses; at most 100. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/people.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c02"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.PeopleService/Get
```

Proto:

```
message GetPersonRequest {
  string church_id = 1;
  string user_id = 2;
}

message GetPersonResponse {
  Member member = 1;
}
```

Reply:

```
{
  "member": {
    "user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c02",
    "display_name": "Amara",
    "full_name": "Amara Bello",
    "email": "amara@harborlight.example",
    "roles": [
      "ROLE_PRODUCER"
    ],
    "version": "r-d1990f97a1f4fe7b",
    "member_since": "2026-10-11T15:02:40Z",
    "has_second_step": true
  }
}
```
