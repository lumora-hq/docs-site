# PeopleService.ListSessions

Lists the devices and tools where a member is logged in at this church. Anyone may list their own.

`gRPC lumora.platform.v1.PeopleService/ListSessions`

Any member · One request, one reply

**Someone else’s.** Owners and administrators may list any member’s, once they have passed a second step.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `user_id` string | Whose. Empty: the caller’s own. |

## Reply

| Field | What it is |
|---|---|
| `sessions` list of Session | Those that still work, newest first, at most 500. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | It is someone else’s, and their role doesn’t allow that. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Session

One device or tool where someone is logged in at the church.

| Field | What it is |
|---|---|
| `session_id` string | The login’s id. |
| `user_id` string | The person’s id. |
| `client` string | What it is: “Apple TV”, “lumora-admin”. May be empty. |
| `created_at` timestamp | When it was made. |
| `last_used_at` timestamp | Absent if it has not been used. Written at most every five minutes. |
| `expires_at` timestamp | When it ends. |
| `current` bool | Whether this is the session the call was made with. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/people.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.PeopleService/ListSessions
```

Proto:

```
message ListSessionsRequest {
  string church_id = 1;
  string user_id = 2;
}

message ListSessionsResponse {
  repeated Session sessions = 1;
}
```

Reply:

```
{
  "sessions": [
    {
      "session_id": "0199f3c8-6f70-7182-9161-a3b4c5d6e701",
      "user_id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c02",
      "client": "lumora-admin",
      "created_at": "2026-12-27T20:21:45Z",
      "last_used_at": "2026-12-27T20:21:45Z",
      "expires_at": "2027-01-26T20:21:45Z",
      "current": true
    }
  ]
}
```
