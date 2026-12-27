# RenewSession

Extends the current session.

`gRPC lumora.remote.v1.RemoteSessionService/RenewSession`

Any role · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `session` Session | The session, with a new expiry and possibly a new role. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### Session

Describes an open session.

| Field | What it is |
|---|---|
| `token` string | The token for the `authorization` metadata. |
| `expires_at` timestamp | When the token stops working unless renewed. |
| `role` Role | The device’s role. |
| `lease_required` bool | Whether this site uses an operator lease for commands. |
| `confirmation_required` list of string | Commands that need `confirmed` set, by name, for example “black-all”. |
| `next_fingerprint` string | During a key rotation, the fingerprint of the gateway’s next key; empty otherwise (see “Key rotation” above). |

### Role

What a device may do.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Not set. |
| `ROLE_VIEWER` 1 | See the current and next slide and the output’s health; no commands. |
| `ROLE_PRESENTER` 2 | Move through slides and control approved live content. |
| `ROLE_OPERATOR` 3 | Presenter, plus black, clear, freeze, media and output controls. |
| `ROLE_PRODUCER` 4 | Operator, plus changing the order of service and live content. |
| `ROLE_ADMINISTRATOR` 5 | Everything, including taking over the lease from another device. |

Proto:

```
message RenewSessionRequest {}

message RenewSessionResponse {
  Session session = 1;
}
```
