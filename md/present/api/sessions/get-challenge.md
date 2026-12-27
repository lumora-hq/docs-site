# GetChallenge

Returns a fresh challenge for [OpenSession](/present/api/sessions/open-session). No session needed.

`gRPC lumora.remote.v1.RemoteSessionService/GetChallenge`

No session needed · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `challenge` bytes | 32 random bytes, usable once, for one minute. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `rate-limited` RESOURCE_EXHAUSTED | Too many attempts from this address. Wait a minute. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |

Proto:

```
message GetChallengeRequest {}

message GetChallengeResponse {
  bytes challenge = 1;
}
```
