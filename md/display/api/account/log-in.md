# LogIn

Logs in with an email and a password. The log-in comes back as a cookie.

`gRPC lumora.display.v1.AccountService/LogIn`

No login needed · One request, one reply

**The log-in is a cookie.** It comes in the reply’s `set-cookie` metadata, as `lumora_display`, and holds for 14 days. Behind https it is called `__Host-lumora_display`. Send it back as `cookie`, together with `origin`.

## Request

| Field | What it is |
|---|---|
| `email` string, required | The account’s email. |
| `password` string, required | Its password. |

## Reply

| Field | What it is |
|---|---|
| `account` Account | Who is now logged in. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | The email and the password don’t go together. |
| `FAILED_PRECONDITION`  | This server hasn’t been set up yet. |
| `RESOURCE_EXHAUSTED`  | Too many tries. Wait 15 minutes. |

## Types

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
  -d '{
  "email": "sam@harborlight.example",
  "password": "<your password>"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.AccountService/LogIn
```

Proto:

```
message LogInRequest {
  string email = 1;
  string password = 2;
}

message LogInResponse {
  Account account = 1;
}
```

Reply:

```
{
  "account": {
    "id": "0193f09b-40aa-7c6d-8b17-e23f5d90a6c1",
    "email": "sam@harborlight.example",
    "name": "Sam Ortega",
    "role": "ROLE_ADMIN"
  }
}
```
