# PeopleService.Invite

Invites someone by email, with the roles they will have once they join. The link works for 14 days. Inviting the same address again changes the open invitation and sends a new link in place of the old one.

`gRPC lumora.platform.v1.PeopleService/Invite`

Owner or administrator · One request, one reply

**It says nothing about accounts.** The answer and the email are the same whether or not the address has an account on this server.

**Owners invite owners.** Only an owner may invite someone as an owner, or change an invitation that would make one.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `email` string, required | Their email address. |
| `roles` list of Role, required | What they will do. At least one. |
| `limits` list of CampusLimit | Which of `roles` are for some campuses only. A role they already have stays as it is. |

## Reply

| Field | What it is |
|---|---|
| `invitation` Invitation | The invitation, as it is now. |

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
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `NO_PUBLIC_URL` FAILED_PRECONDITION | The server doesn’t know its public address, so it can’t make a link. |
| `RATE_LIMITED` RESOURCE_EXHAUSTED | 100 invitations an hour, and 10 to one address. A church new to the server has fewer at first. |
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
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c402a",
  "church_id": "harbor-light",
  "email": "pat@harborlight.example",
  "roles": [
    "ROLE_PRODUCER"
  ],
  "limits": [
    {
      "role": "ROLE_PRODUCER",
      "campus_ids": [
        "downtown"
      ]
    }
  ]
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.PeopleService/Invite
```

Proto:

```
message InvitePersonRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string email = 3;
  repeated Role roles = 4;
  repeated CampusLimit limits = 5;
}

message InvitePersonResponse {
  Invitation invitation = 1;
}
```

Reply:

```
{
  "invitation": {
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
}
```
