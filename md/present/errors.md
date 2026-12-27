# Errors

Every reason Present may give for saying no, and what to do about it.

A refused call has a gRPC status and, in the trailing metadata `lumora-remote-reason`, one of these reasons. Decide by the reason, not by the message.

| Reason | Status | What to do |
|---|---|---|
| `no-session` | `UNAUTHENTICATED` | Open a new session on this connection. Never send again the command that met it. |
| `not-permitted` | `PERMISSION_DENIED` | The device’s role is too low. Someone at the Mac can raise it. |
| `lease-required` | `PERMISSION_DENIED` | Another device has control. |
| `stale-instance` | `FAILED_PRECONDITION` | Present was started again. Read the status and let the person choose again. |
| `confirmation-needed` | `FAILED_PRECONDITION` | Ask the person, then send it with `confirmed` set. |
| `remote-disabled` | `FAILED_PRECONDITION` | Remote control is switched off in Present. |
| `not-found` | `NOT_FOUND` | There is no such thing. |
| `invalid-argument` | `INVALID_ARGUMENT` | A field isn’t as it should be. |
| `invalid-command-id` | `INVALID_ARGUMENT` | `command_id` is missing, or isn’t a UUID. |
| `pairing-expired` | `FAILED_PRECONDITION` | The code was used, or has run out. |
| `pairing-declined` | `FAILED_PRECONDITION` | Someone at the Mac said no. |
| `rate-limited` | `RESOURCE_EXHAUSTED` | Wait, then try again. |
| `desktop-unavailable` | `UNAVAILABLE` | Present’s core isn’t answering. |
| `not-listening` | `FAILED_PRECONDITION` | Open the notebook stream and wait for its first message. |
| `replaced` | `ABORTED` | A newer stream of this device took this one’s place. |

## When Present itself says no

A command can be fine and still not possible, like Next on the last slide. Then the trailing metadata `lumora-error-reason` says why:

| Reason | What it means |
|---|---|
| `at-end` | There is no next slide. |
| `invalid-transition` | It makes no sense now, like Previous before anything is shown. |
| `recovery-pending` | Present was restarted and is asking a question on the Mac. |
| `revision-mismatch` | The plan was changed since you read it. |

## Limits

| Call | Limit |
|---|---|
| Commands, for a session | 30 at once, then 20 a second |
| Commands, for a device | 60 at once, then 40 a second |
| `BeginPairing` | 5 a minute from one address |
| `GetChallenge` and `AwaitPairing` | 30 a minute from one address |
| `OpenSession` that fails | 10 a minute from one address |
