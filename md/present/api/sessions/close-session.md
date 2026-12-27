# CloseSession

Ends the current session.

`gRPC lumora.remote.v1.RemoteSessionService/CloseSession`

Any role · One request, one reply

## Request

It has no fields.

## Reply

It has no fields.

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

Proto:

```
message CloseSessionRequest {}

message CloseSessionResponse {}
```
