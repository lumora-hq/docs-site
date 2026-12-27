# ResetPassword

Gives someone a new code to set a password with. Their old password stops working and every log-in of theirs ends at once.

`gRPC lumora.display.v1.PeopleService/ResetPassword`

Administrator · One request, one reply

**Nothing is sent to anyone.** The code is in this reply and is never shown again. Pass it on yourself.

## Request

| Field | What it is |
|---|---|
| `id` string, required | The account’s id. It can’t be your own. |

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
| `FAILED_PRECONDITION`  | It is your own account, or no administrator who can log in would be left. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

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

Proto:

```
message ResetPasswordRequest { string id = 1; }

message PersonCode {
  Person person = 1;
  string code = 2; // 12 characters. Only a hash of it is kept, so it is never shown again
}
```
