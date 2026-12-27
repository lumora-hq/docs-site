# DeleteGroup

Deletes a group that has no screens.

`gRPC lumora.display.v1.FleetService/DeleteGroup`

Administrator · One request, one reply

## Request

| Field | What it is |
|---|---|
| `id` string, required | The group’s id. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `FAILED_PRECONDITION`  | It still has screens, or a schedule uses it. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

Proto:

```
message DeleteGroupRequest { string id = 1; }

message DeleteGroupResponse {}
```
