# RevokeDevice

Removes a screen for good. It clears its content the next time it reaches the server.

`gRPC lumora.display.v1.FleetService/RevokeDevice`

Administrator · One request, one reply

**This can’t be undone.** The key never works again. To use the screen later, pair it anew: it then makes another key.

## Request

| Field | What it is |
|---|---|
| `id` string, required | The screen’s id. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

Proto:

```
message RevokeDeviceRequest { string id = 1; }

message RevokeDeviceResponse {}
```
