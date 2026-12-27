# AcquireLease

Takes the operator lease, if the site uses one and nobody else holds it, or if `take_over` is set and the role allows it.

`gRPC lumora.remote.v1.RemoteSessionService/AcquireLease`

Presenter or higher · One request, one reply

## Request

| Field | What it is |
|---|---|
| `take_over` bool | Take it from another device. |

## Reply

| Field | What it is |
|---|---|
| `expires_at` timestamp | When the lease lapses unless the device keeps its status stream open. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `not-permitted` PERMISSION_DENIED | The device’s role is too low. This needs Presenter or higher. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

Swift:

```
import LumoraRemoteClient

try await controller.acquireLease(takeOver: false)
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

val outcome = controller.acquireLease()
```

Proto:

```
message AcquireLeaseRequest {
  bool take_over = 1;
}

message AcquireLeaseResponse {
  google.protobuf.Timestamp expires_at = 1;
}
```
