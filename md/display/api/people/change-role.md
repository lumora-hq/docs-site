# ChangeRole

Changes what someone may do, from their next request on.

`gRPC lumora.display.v1.PeopleService/ChangeRole`

Administrator · One request, one reply

## Request

| Field | What it is |
|---|---|
| `id` string, required | The account’s id. It can’t be your own. |
| `role` Role, required | Their new role. |

## Reply

| Field | What it is |
|---|---|
| `account` Account | The account itself. |
| `added_at` timestamp | When they were invited. |
| `last_log_in_at` timestamp | When they last logged in. Absent: never. |
| `code_expires_at` timestamp | There while they have no password: until when their code works. It may be in the past. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `FAILED_PRECONDITION`  | It is your own account, or no administrator would be left. |
| `INVALID_ARGUMENT`  | The role is missing. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

## Types

### Role

What an account may do. A higher role may do all that a lower one may.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Never used. |
| `ROLE_VIEWER` 1 | Sees everything, changes nothing. |
| `ROLE_EDITOR` 2 | Changes content and schedules, publishes, and puts up messages. |
| `ROLE_ADMIN` 3 | Also looks after screens, groups and people, and puts up emergency messages. |

### Account

Someone who may log in.

| Field | What it is |
|---|---|
| `id` string | The account’s id. |
| `email` string | What they log in with. |
| `name` string | Their name. It is shown beside what they publish. |
| `role` Role | What they may do. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "id": "0193f09b-40aa-7c6d-8b17-e23f5d90a6c2",
  "role": "ROLE_ADMIN"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.PeopleService/ChangeRole
```

Proto:

```
message ChangeRoleRequest {
  string id = 1;
  Role role = 2;
}

message Person {
  Account account = 1;
  google.protobuf.Timestamp added_at = 2;
  google.protobuf.Timestamp last_log_in_at = 3; // absent: never
  google.protobuf.Timestamp code_expires_at = 4;
}
```
