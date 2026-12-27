# SetMessage

Shows or clears a message, on stage displays or to the room.

`gRPC lumora.remote.v1.OutputControlService/SetMessage`

Operator or higher · One request, one reply · Safe to retry on the same connection

**Accepted is not on screen yet.** The reply means Present took the command. The status stream says when the outputs show it, at the reply’s `sequence`.

## Request

| Field | What it is |
|---|---|
| `command.command_id` string, required | Client-generated UUID. |
| `command.instance_id` string, required | `instance_id` of the status the client was showing when the person acted. Required: a command against another run is refused with `stale-instance`. |
| `command.confirmed` bool | Set when the person confirmed an action listed in `Session.confirmation_required`. |
| `target` MessageTarget | Who sees it. |
| `text` string | The text. Empty clears the message for that target. |

## Reply

| Field | What it is |
|---|---|
| `command_id` string | The command’s id. |
| `duplicate` bool | Whether this id had been seen before; the result is the first one. |
| `sequence` uint64 | The status sequence that includes the command’s effect. The stream will reach it. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Turn the controls off, open a new session and follow the status again. Do not send the command again. |
| `not-permitted` PERMISSION_DENIED | The device’s role is too low. This needs Operator or higher. |
| `lease-required` PERMISSION_DENIED | This church lets one device control at a time, and this one doesn’t have control. |
| `stale-instance` FAILED_PRECONDITION | Present was started again. Read the status, and let the person choose again. |
| `invalid-command-id` INVALID_ARGUMENT | `command_id` is missing or isn’t a UUID. |
| `rate-limited` RESOURCE_EXHAUSTED | Too many commands. One session may send 30 at once, then 20 a second. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### MessageTarget

Who sees a message.

| Value | What it means |
|---|---|
| `MESSAGE_TARGET_UNSPECIFIED` 0 | Not set. |
| `MESSAGE_TARGET_STAGE` 1 | Stage displays only: for the people on the platform. |
| `MESSAGE_TARGET_AUDIENCE` 2 | The room: shown over the slide on audience outputs. |

Swift:

```
import LumoraRemoteClient

let outcome = await controller.send(
  .setMessage(.stage, text: "Two minutes"),
  shownInstance: update.instanceID,
  confirmed: false
)
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

// The client adds the command id and the run.
val outcome = controller.setMessage(MessageTarget.STAGE, "Two minutes")
```

Proto:

```
message SetMessageRequest {
  Command command = 1;
  MessageTarget target = 2;
  string text = 3;
}

message CommandReply {
  string command_id = 1;
  bool duplicate = 2;
  uint64 sequence = 3;
}
```
