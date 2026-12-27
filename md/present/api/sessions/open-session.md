# OpenSession

Proves the device holds its key and returns a session token.

`gRPC lumora.remote.v1.RemoteSessionService/OpenSession`

No session needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `device_id` string | The device. |
| `challenge` bytes | The challenge from [GetChallenge](/present/api/sessions/get-challenge). |
| `signature` bytes | ECDSA P-256 signature with SHA-256, DER-encoded, over the bytes of “lumora-remote-session-v1” ‖ 0x00 ‖ challenge ‖ desktop id (UTF-8) ‖ 0x00 ‖ device id (UTF-8). |
| `app_version` string | Version of the controller app, for the device list. |
| `api_version` uint32 | Remote API major version the client chose: the highest both sides speak. It decides how the session is bound (see “API versions” above). |

## Reply

| Field | What it is |
|---|---|
| `session` Session | The session. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `rate-limited` RESOURCE_EXHAUSTED | Too many attempts from this address. Wait a minute. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |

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
message OpenSessionRequest {
  string device_id = 1;
  bytes challenge = 2;
  bytes signature = 3;
  string app_version = 4;
  uint32 api_version = 5;
}

message OpenSessionResponse {
  Session session = 1;
}
```
