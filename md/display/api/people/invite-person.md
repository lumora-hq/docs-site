# InvitePerson

Makes an account without a password, and a code that sets one within 7 days.

`gRPC lumora.display.v1.PeopleService/InvitePerson`

Administrator · One request, one reply

**Nothing is sent to anyone.** The code is in this reply and is never shown again. Pass it on yourself.

## Request

| Field | What it is |
|---|---|
| `name` string, required | Their name. |
| `email` string, required | Their email, which they will log in with. |
| `role` Role, required | What they may do. |

## Reply

| Field | What it is |
|---|---|
| `person` Person | Who the code is for. |
| `code` string | 12 characters, for [UseCode](/display/api/account/use-code). It works for 7 days after an invitation. After a reset it works for one day, or 7 for someone who has never logged in. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `ALREADY_EXISTS`  | There is an account with this email. |
| `INVALID_ARGUMENT`  | The name, the email or the role is missing or can’t be right. |

## Types

### Role

What an account may do. A higher role may do all that a lower one may.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Never used. |
| `ROLE_VIEWER` 1 | Sees everything, changes nothing. |
| `ROLE_EDITOR` 2 | Changes content and schedules, publishes, and puts up messages. |
| `ROLE_ADMIN` 3 | Also looks after screens, groups and people, and puts up emergency messages. |

### Person

An account, and how it is used.

| Field | What it is |
|---|---|
| `account` Account | The account itself. |
| `added_at` timestamp | When they were invited. |
| `last_log_in_at` timestamp | When they last logged in. Absent: never. |
| `code_expires_at` timestamp | There while they have no password: until when their code works. It may be in the past. |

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
  "name": "Ruth Adeyemi",
  "email": "ruth@harborlight.example",
  "role": "ROLE_EDITOR"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.PeopleService/InvitePerson
```

Proto:

```
message InvitePersonRequest {
  string name = 1;
  string email = 2;
  Role role = 3;
}

message PersonCode {
  Person person = 1;
  string code = 2; // 12 characters. Only a hash of it is kept, so it is never shown again
}
```

Reply:

```
{
  "person": {
    "account": {
      "id": "0193f09b-40aa-7c6d-8b17-e23f5d90a6c2",
      "email": "ruth@harborlight.example",
      "name": "Ruth Adeyemi",
      "role": "ROLE_EDITOR"
    },
    "added_at": "2026-12-29T16:00:00Z",
    "code_expires_at": "2027-01-05T16:00:00Z"
  },
  "code": "K7MWQX4RB2TN"
}
```
