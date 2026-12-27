# GetStatus

Says whether this server has been set up, which version it runs, and who is logged in.

`gRPC lumora.display.v1.AccountService/GetStatus`

No login needed · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `set_up` bool | Whether the church and its first administrator have been made. |
| `account` Account | Who is logged in. Absent when nobody is. |
| `church_name` string | The church’s name. Only for someone logged in. |
| `version` string | The server’s version. |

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
  127.0.0.1:8490 \
  lumora.display.v1.AccountService/GetStatus
```

Proto:

```
message GetStatusRequest {}

message GetStatusResponse {
  bool set_up = 1;
  Account account = 2; // absent: nobody
  string church_name = 3; // only when logged in
  string version = 4;
}
```

Reply:

```
{
  "set_up": true,
  "account": {
    "id": "0193f09b-40aa-7c6d-8b17-e23f5d90a6c1",
    "email": "sam@harborlight.example",
    "name": "Sam Ortega",
    "role": "ROLE_ADMIN"
  },
  "church_name": "Harbor Light",
  "version": "0.1.0"
}
```
