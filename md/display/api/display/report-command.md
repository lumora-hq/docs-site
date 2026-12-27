# ReportCommand

Takes a screen’s word on what came of a command.

`gRPC lumora.display.v1.DisplayService/ReportCommand`

A paired screen · One request, one reply

**For players.** Send `authorization: Bearer <token>` with the token from [OpenSession](/display/api/enrollment/open-session). A screen reaches only what is its own.

## Request

| Field | What it is |
|---|---|
| `device_id` string, required | The screen’s own id. |
| `command_id` string, required | The command’s id. |
| `result` CommandResult, required | What came of it. |
| `detail` string | More, in words for people. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | The token has ended. Open another session with [OpenSession](/display/api/enrollment/open-session) and try once more. |
| `PERMISSION_DENIED`  | With the metadata `lumora-reason: device-revoked`, this screen was removed. Clear its content and its key, and pair it again. Without it, change nothing. |
| `INVALID_ARGUMENT`  | The result is missing. |
| `NOT_FOUND`  | This screen was never sent that command. |

## Types

### CommandResult

What came of a command.

| Value | What it means |
|---|---|
| `COMMAND_RESULT_UNSPECIFIED` 0 | Not allowed. |
| `COMMAND_RESULT_ACCEPTED` 1 | The player is about to do it. Another report follows. |
| `COMMAND_RESULT_APPLIED` 2 | It is done. |
| `COMMAND_RESULT_FAILED` 3 | It could not be done. `detail` says why. |
| `COMMAND_RESULT_EXPIRED` 4 | It came too late, and was not done. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/display.proto \
  -H "authorization: Bearer $TOKEN" \
  -d '{
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431",
  "command_id": "01943cb0-3e15-7c42-b9d6-7f08a2c4e5b1",
  "result": "COMMAND_RESULT_APPLIED"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.DisplayService/ReportCommand
```

Proto:

```
message CommandReport {
  string device_id = 1;
  string command_id = 2;
  CommandResult result = 3;
  string detail = 4;
}

message CommandReportAck {}
```
