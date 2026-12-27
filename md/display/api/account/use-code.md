# UseCode

Sets a password with a code from an administrator or from the server’s data folder, and logs in. A code works once, and using it ends every log-in the account had.

`gRPC lumora.display.v1.AccountService/UseCode`

No login needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `code` string, required | The code as it was typed. Spaces, dashes and small letters don’t matter. |
| `password` string, required | The new password: at least 6 characters, with a capital letter and a special character. |

## Reply

| Field | What it is |
|---|---|
| `account` Account | Who is now logged in. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `INVALID_ARGUMENT`  | The code is wrong, was used or has run out, or the password is too weak. |
| `RESOURCE_EXHAUSTED`  | More than 20 tries in 15 minutes from this address. Wait. |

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

Proto:

```
message UseCodeRequest {
  string code = 1; // as typed: spaces, dashes and small letters do not matter
  string password = 2;
}

message LogInResponse {
  Account account = 1;
}
```
