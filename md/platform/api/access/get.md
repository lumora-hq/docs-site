# AccessService.Get

Says who the token belongs to, and what they may do at the church. A good first call: it works for every member, and tells you whether a second step is missing.

`gRPC lumora.platform.v1.AccessService/Get`

Any member · One request, one reply

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |

## Reply

| Field | What it is |
|---|---|
| `user_id` string | The person’s id. |
| `display_name` string | What they are called: “Pat”. |
| `full_name` string | Their full name. |
| `church_id` string | The church’s id. |
| `church_name` string | The church’s name. |
| `church_time_zone` string | An IANA name. Empty if the church has not said. |
| `church_suspended` bool | Whether the church is suspended. Most of `permissions` is then refused. |
| `roles` list of Role | The roles that count now. Only viewer, for someone who hasn’t passed a second step. |
| `roles_waiting` list of Role | The roles that will count once they pass a second step with this login. Empty when all of them count. |
| `limits` list of CampusLimit | Which of the roles in either list are for some campuses only. |
| `staff_until` timestamp | Until when their staff roles count. Not set when none does. |
| `permissions` list of PermissionReach | What they may do now, each once. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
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

### CampusLimit

Limits one role to some campuses. Its holder changes only what belongs to those campuses alone, and reads everything. Any role but owner, administrator and viewer can be limited.

| Field | What it is |
|---|---|
| `role` Role | One of the roles beside it. |
| `campus_ids` list of string | At least one, each one of the church’s campuses; at most 100. |

### PermissionReach

A permission, and how much of the church it is for.

| Field | What it is |
|---|---|
| `permission` Permission | The permission. |
| `whole_church` bool | It is for the whole church, and `within` is empty. |
| `within` list of CampusSet | Otherwise, it is for what belongs only to the campuses of one of these sets. There is a set for each limited role. Two sets don’t add up: something at both campuses needs one set with both. Reading is never limited. |

### Permission

Something that a role lets its holder do.

| Value | What it means |
|---|---|
| `PERMISSION_UNSPECIFIED` 0 | Not set. |
| `PERMISSION_OWN` 1 | What only an owner does: suspend the church, delete it, export it, turn passwords on or off, and give or take the owner role. |
| `PERMISSION_ADMINISTER` 2 | Run the church: its details, people, campuses, ways to log in, stream keys and AI settings. |
| `PERMISSION_MANAGE_MEDIA` 3 | Keep the library: messages and their recordings. Series, speakers and collections need it for the whole church. |
| `PERMISSION_PUBLISH` 4 | Publish messages and take them down. |
| `PERMISSION_SCHEDULE` 5 | Schedule, change and cancel services. |
| `PERMISSION_RUN_SERVICES` 6 | See the schedule, and start and end services. |
| `PERMISSION_SEE_STAFF_LISTS` 7 | See the lists that are for staff of any role: the church’s campuses. |

### CampusSet

Some of the church’s campuses, by id.

| Field | What it is |
|---|---|
| `campus_ids` list of string | The campuses’ ids. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/access.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.AccessService/Get
```

Proto:

```
message GetAccessRequest {
  string church_id = 1;
}

message GetAccessResponse {
  string user_id = 1;
  string display_name = 2;
  string full_name = 3;
  string church_id = 4;
  string church_name = 5;
  string church_time_zone = 6;
  bool church_suspended = 7;
  repeated Role roles = 8;
  repeated Role roles_waiting = 9;
  repeated CampusLimit limits = 10;
  google.protobuf.Timestamp staff_until = 11;
  repeated PermissionReach permissions = 12;
}
```

Reply:

```
{
  "user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c02",
  "display_name": "Amara",
  "full_name": "Amara Bello",
  "church_id": "harbor-light",
  "church_name": "Harbor Light",
  "church_time_zone": "America/New_York",
  "roles": [
    "ROLE_PRODUCER"
  ],
  "staff_until": "2026-12-28T08:21:45Z",
  "permissions": [
    {
      "permission": "PERMISSION_SCHEDULE",
      "whole_church": true
    },
    {
      "permission": "PERMISSION_RUN_SERVICES",
      "whole_church": true
    },
    {
      "permission": "PERMISSION_SEE_STAFF_LISTS",
      "whole_church": true
    }
  ]
}
```
