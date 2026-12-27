# ListPeople

Lists everyone who may log in, by name.

`gRPC lumora.display.v1.PeopleService/ListPeople`

Administrator · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `people` list of Person | Everyone, by name. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |

## Types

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

### Role

What an account may do. A higher role may do all that a lower one may.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Never used. |
| `ROLE_VIEWER` 1 | Sees everything, changes nothing. |
| `ROLE_EDITOR` 2 | Changes content and schedules, publishes, and puts up messages. |
| `ROLE_ADMIN` 3 | Also looks after screens, groups and people, and puts up emergency messages. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  127.0.0.1:8490 \
  lumora.display.v1.PeopleService/ListPeople
```

Proto:

```
message ListPeopleRequest {}

message ListPeopleResponse { repeated Person people = 1; }
```

Reply:

```
{
  "people": [
    {
      "account": {
        "id": "0193f09b-40aa-7c6d-8b17-e23f5d90a6c2",
        "email": "ruth@harborlight.example",
        "name": "Ruth Adeyemi",
        "role": "ROLE_EDITOR"
      },
      "added_at": "2026-12-29T16:00:00Z",
      "code_expires_at": "2027-01-05T16:00:00Z"
    },
    {
      "account": {
        "id": "0193f09b-40aa-7c6d-8b17-e23f5d90a6c1",
        "email": "sam@harborlight.example",
        "name": "Sam Ortega",
        "role": "ROLE_ADMIN"
      },
      "added_at": "2026-12-01T17:30:00Z",
      "last_log_in_at": "2026-12-29T15:55:00Z"
    }
  ]
}
```
