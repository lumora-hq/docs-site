# AwaitPairing

Waits for the operator’s answer, for at most two minutes.

`gRPC lumora.remote.v1.PairingService/AwaitPairing`

No session needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `pairing_id` string | The request. |

## Reply

| Field | What it is |
|---|---|
| `outcome` PairingOutcome | How the request ended. |
| `device_id` string | For an approved device: its id, used with [OpenSession](/present/api/sessions/open-session). |
| `role` Role | The role it was given. |
| `desktop_id` string | The desktop’s id and name, to remember. |
| `desktop_name` string | The Mac’s name, to remember. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `pairing-expired` FAILED_PRECONDITION | The code was used, or its two minutes are over. Make a new one. |
| `pairing-declined` FAILED_PRECONDITION | Someone at the Mac said no. |
| `rate-limited` RESOURCE_EXHAUSTED | Too many attempts from this address. Wait a minute. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |

## Types

### PairingOutcome

How a pairing request ended.

| Value | What it means |
|---|---|
| `PAIRING_OUTCOME_UNSPECIFIED` 0 | Not set. |
| `PAIRING_OUTCOME_PENDING` 1 | Still waiting; call [AwaitPairing](/present/api/pairing/await-pairing) again. |
| `PAIRING_OUTCOME_APPROVED` 2 | Approved. |
| `PAIRING_OUTCOME_DECLINED` 3 | Declined by the operator. |
| `PAIRING_OUTCOME_EXPIRED` 4 | Nobody answered in time. |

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

Swift:

```
import LumoraRemoteClient

// Calls again by itself while the answer is pending.
let desktop = try await client.awaitApproval(pending)
```

Proto:

```
message AwaitPairingRequest {
  string pairing_id = 1;
}

message AwaitPairingResponse {
  PairingOutcome outcome = 1;
  string device_id = 2;
  Role role = 3;
  string desktop_id = 4;
  string desktop_name = 5;
}
```
