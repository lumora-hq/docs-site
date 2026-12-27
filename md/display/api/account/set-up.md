# SetUp

Makes the church and its first administrator, and logs in. It works once, with the setup code that the server printed when it started.

`gRPC lumora.display.v1.AccountService/SetUp`

No login needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `setup_code` string, required | The code that the server printed. Spaces, dashes and small letters don’t matter. |
| `church_name` string, required | The church’s name. |
| `time_zone` string, required | The time zone of the first screen group, “Lobby”, as `America/Chicago`. |
| `name` string, required | The first administrator’s name. |
| `email` string, required | Their email. |
| `password` string, required | At least 6 characters, with a capital letter and a special character. |

## Reply

| Field | What it is |
|---|---|
| `account` Account | Who is now logged in. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `FAILED_PRECONDITION`  | This server has been set up already. Log in. |
| `INVALID_ARGUMENT`  | The setup code is wrong, or a field isn’t as it should be. The message says which. |
| `RESOURCE_EXHAUSTED`  | More than 10 tries in 15 minutes from this address. Wait. |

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
  "setup_code": "K7MW-QX4R-B2TN",
  "church_name": "Harbor Light",
  "time_zone": "America/Chicago",
  "name": "Sam Ortega",
  "email": "sam@harborlight.example",
  "password": "<a new password>"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.AccountService/SetUp
```

Proto:

```
message SetUpRequest {
  string setup_code = 1;
  string church_name = 2;
  string time_zone = 3; // of the first screen group, "Lobby"
  string name = 4;
  string email = 5;
  string password = 6; // at least 6 characters, with a capital letter and a special character
}

message LogInResponse {
  Account account = 1;
}
```
