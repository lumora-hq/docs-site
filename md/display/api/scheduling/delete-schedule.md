# DeleteSchedule

Deletes a schedule.

`gRPC lumora.display.v1.SchedulingService/DeleteSchedule`

Editor or higher · One request, one reply

**Nothing on a screen changes yet.** Screens show what was published. Call [PublishLayout](/display/api/display/publish-layout) when it is ready.

## Request

| Field | What it is |
|---|---|
| `id` string, required | The schedule’s id. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

Proto:

```
message DeleteScheduleRequest { string id = 1; }

message DeleteScheduleResponse {}
```
