# DenyEnrollment

Turns the screen that shows this code away.

`gRPC lumora.display.v1.FleetService/DenyEnrollment`

Administrator · One request, one reply

## Request

| Field | What it is |
|---|---|
| `code` string, required | The six letters and numbers on the screen. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `NOT_FOUND`  | No screen shows this code now. |
| `RESOURCE_EXHAUSTED`  | 20 wrong codes in 15 minutes. Wait. |

Proto:

```
message DenyEnrollmentRequest { string code = 1; }

message DenyEnrollmentResponse {}
```
