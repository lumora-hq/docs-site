# PeopleService.List

Lists the church’s members and, on the first page, its open invitations. Give `query`, `who`, `roles` or another of the filters to find some of them.

`gRPC lumora.platform.v1.PeopleService/List`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `page_size` int32 | At most 200; 50 when 0. |
| `page_token` string | The `next_page_token` of the page before, with the same filters and order. Empty for the first. |
| `query` string | Part of a name or an email address, 2 to 100 characters. |
| `who` PeopleFilter | Which members. |
| `roles` list of Role | Those with any of these roles. Empty: whatever their roles. |
| `campus_id` string | Those with a role that is limited to this campus, alone or among others. Together with `roles`, it is one of those that is. |
| `whole_church` bool | Those with a role other than viewer that is for the whole church. Together with `roles`, it is one of those that is. |
| `has_second_step` bool, one of these | Those who have a second step that counts here, or those who have none. No invitation is among either. |
| `order` PeopleOrder | The order. Not set: by name. |
| `page` int32 | Which page, counted from 1, in place of `page_token`. Past the end, you get the last one. The answer then says how many people there are. 0: by `page_token`. |

## Reply

| Field | What it is |
|---|---|
| `members` list of Member | The members. |
| `next_page_token` string | Empty when there are no more. |
| `invitations` list of Invitation | The open invitations, newest first, at most 200. Only on the first page, and only those your filters ask for. |
| `total` int32, one of these | How many the question asks for, on every page. Set only when the request names a `page`. |
| `page` int32 | Which page this is. 0 when the request named none. |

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

### PeopleFilter

Which members a list is of.

| Value | What it means |
|---|---|
| `PEOPLE_FILTER_UNSPECIFIED` 0 | Not set: everyone. |
| `PEOPLE_FILTER_EVERYONE` 1 | Everyone, by name. |
| `PEOPLE_FILTER_STAFF` 2 | Those with a role other than viewer. |
| `PEOPLE_FILTER_NOT_STAFF` 3 | Those who are viewers and nothing more. |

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

### PeopleOrder

The order of a list that asks for some of the people.

| Value | What it means |
|---|---|
| `PEOPLE_ORDER_UNSPECIFIED` 0 | Not set: by name. |
| `PEOPLE_ORDER_NAME` 1 | By name. |
| `PEOPLE_ORDER_NEWEST` 2 | Those who came to the church last, first. |
| `PEOPLE_ORDER_OLDEST` 3 | Those who have been there longest, first. |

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

### Invitation

A church’s request that someone join it.

| Field | What it is |
|---|---|
| `invitation_id` string | The invitation’s id. |
| `email` string | The address it was sent to. |
| `roles` list of Role | The roles they will have. |
| `state` InvitationState | Where it stands. |
| `created_at` timestamp | When it was made. |
| `expires_at` timestamp | When it ends. |
| `invited_by_user_id` string | Who invited them. |
| `limits` list of CampusLimit | Which of `roles` will be for some campuses only. |

### CampusLimit

Limits one role to some campuses. Its holder changes only what belongs to those campuses alone, and reads everything. Any role but owner, administrator and viewer can be limited.

| Field | What it is |
|---|---|
| `role` Role | One of the roles beside it. |
| `campus_ids` list of string | At least one, each one of the church’s campuses; at most 100. |

### InvitationState

Where an invitation is.

| Value | What it means |
|---|---|
| `INVITATION_STATE_UNSPECIFIED` 0 | Not set. |
| `INVITATION_STATE_PENDING` 1 | Waiting for the person. |
| `INVITATION_STATE_ACCEPTED` 2 | They joined. |
| `INVITATION_STATE_REVOKED` 3 | It was withdrawn. |
| `INVITATION_STATE_EXPIRED` 4 | It ran out before the person accepted. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/people.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "who": "PEOPLE_FILTER_STAFF"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.PeopleService/List
```

Proto:

```
message ListPeopleRequest {
  string church_id = 1;
  int32 page_size = 2;
  string page_token = 3;
  string query = 4;
  PeopleFilter who = 5;
  repeated Role roles = 6;
  string campus_id = 7;
  bool whole_church = 8;
  optional bool has_second_step = 9;
  PeopleOrder order = 10;
  int32 page = 11;
}

message ListPeopleResponse {
  repeated Member members = 1;
  string next_page_token = 2;
  repeated Invitation invitations = 3;
  optional int32 total = 4;
  int32 page = 5;
}
```

Reply:

```
{
  "members": [
    {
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
  ],
  "invitations": [
    {
      "invitation_id": "0199f3b0-1d20-7c3e-8a11-94c0d1e2f301",
      "email": "pat@harborlight.example",
      "roles": [
        "ROLE_PRODUCER"
      ],
      "state": "INVITATION_STATE_PENDING",
      "created_at": "2026-12-27T20:21:45Z",
      "expires_at": "2027-01-10T20:21:45Z",
      "invited_by_user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c01",
      "limits": [
        {
          "role": "ROLE_PRODUCER",
          "campus_ids": [
            "downtown"
          ]
        }
      ]
    }
  ]
}
```
