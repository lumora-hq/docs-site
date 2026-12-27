# ChangePassword

Changes your own password, and ends every other log-in of your account.

`gRPC lumora.display.v1.AccountService/ChangePassword`

Anyone logged in · One request, one reply

## Request

| Field | What it is |
|---|---|
| `current` string, required | The password you have now. |
| `new` string, required | The new one: at least 6 characters, with a capital letter and a special character. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | The current password is wrong, or the new one is too weak. |
| `ABORTED`  | An administrator reset the password meanwhile. Log in with the new code. |
| `RESOURCE_EXHAUSTED`  | More than 10 tries in 15 minutes. Wait. |

Proto:

```
message ChangePasswordRequest {
  string current = 1;
  string new = 2;
}

message ChangePasswordResponse {}
```
