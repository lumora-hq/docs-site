# SendCommand

Asks a screen to show its name, or to start again. It is told at once, and the request ends after a minute.

`gRPC lumora.display.v1.FleetService/SendCommand`

Administrator · One request, one reply

## Request

| Field | What it is |
|---|---|
| `device_id` string, required | The screen’s id. |
| `kind` CommandKind, required | What to ask of it. |

## Reply

| Field | What it is |
|---|---|
| `id` string | Its id. A player does the same one only once. |
| `kind` CommandKind | What to do. |
| `expires_at` timestamp | A minute after it was sent. A player never does it later than this. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `FAILED_PRECONDITION`  | This player can’t restart its computer. `capabilities.can_reboot` says who can. |
| `INVALID_ARGUMENT`  | The command is missing. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

## Types

### CommandKind

What a screen can be asked to do.

| Value | What it means |
|---|---|
| `COMMAND_KIND_UNSPECIFIED` 0 | Not allowed. |
| `COMMAND_KIND_IDENTIFY` 1 | Shows its name for ten seconds, so you can see which screen it is. |
| `COMMAND_KIND_RELOAD` 2 | Starts its picture again. |
| `COMMAND_KIND_REBOOT` 3 | Restarts its computer. Only for a player with `can_reboot`. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431",
  "kind": "COMMAND_KIND_IDENTIFY"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.FleetService/SendCommand
```

Proto:

```
message SendCommandRequest {
  string device_id = 1;
  CommandKind kind = 2;
}

message DeviceCommand {
  string id = 1; // a player runs an id once
  CommandKind kind = 2;
  google.protobuf.Timestamp expires_at = 3; // never run after this
}
```

Reply:

```
{
  "id": "01943cb0-3e15-7c42-b9d6-7f08a2c4e5b1",
  "kind": "COMMAND_KIND_IDENTIFY",
  "expires_at": "2027-01-03T15:11:00Z"
}
```
