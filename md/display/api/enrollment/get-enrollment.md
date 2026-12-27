# GetEnrollment

Asks whether someone has approved the code yet. Call it every three seconds.

`gRPC lumora.display.v1.EnrollmentService/GetEnrollment`

No login needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `enrollment_id` string, required | From BeginEnrollment. |
| `signature` bytes, required | Over `challenge`, with the context `lumora.display.v1.enroll`. [How to sign](/display/write-a-player#sign-with-a-context). |

## Reply

| Field | What it is |
|---|---|
| `state` EnrollmentState | How far it is. |
| `device_id` string | The screen’s id, once approved. The fields after it come then too. |
| `device_name` string | What people called it. |
| `signing_keys` list of SigningKey | The server’s keys. Trust these and no others. |
| `tenant_id` string | The church’s id. Take nothing that has another. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | The signature isn’t right. |
| `NOT_FOUND`  | It is over. Begin again and show a new code. |

## Types

### EnrollmentState

How far an enrolment is.

| Value | What it means |
|---|---|
| `ENROLLMENT_STATE_UNSPECIFIED` 0 | Never used. |
| `ENROLLMENT_STATE_WAITING` 1 | Nobody has said anything yet. Ask again. |
| `ENROLLMENT_STATE_APPROVED` 2 | It is one of the church’s screens now. Keep the rest of the answer. |
| `ENROLLMENT_STATE_DENIED` 3 | Someone said no. |
| `ENROLLMENT_STATE_EXPIRED` 4 | The ten minutes are over. Begin again. |

### SigningKey

A key that the server signs with.

| Field | What it is |
|---|---|
| `key_id` string | Its name. |
| `public_key` bytes | Its public half, 32 bytes. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/enrollment.proto \
  -d '{
  "enrollment_id": "01943c80-17e6-7d4f-86a9-b45c02f7e3d1",
  "signature": "q0Z7w1yKc5uRj8bXn3mFh6tLpVe2sGd9oAiTzQkWfYr4BxNvCgHlEuDaMPJ1S0O7KIUt5XyRbZq3wLn8cFmDhQ=="
}' \
  127.0.0.1:8490 \
  lumora.display.v1.EnrollmentService/GetEnrollment
```

Proto:

```
message GetEnrollmentRequest {
  string enrollment_id = 1;
  bytes signature = 2; // context "lumora.display.v1.enroll", over the challenge
}

message GetEnrollmentResponse {
  EnrollmentState state = 1;
  string device_id = 2; // once approved, as is the rest
  string device_name = 3;
  repeated SigningKey signing_keys = 4;
  string tenant_id = 5; // whose content it takes, and nobody else's
}
```

Reply:

```
{
  "state": "ENROLLMENT_STATE_APPROVED",
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431",
  "device_name": "Front doors",
  "signing_keys": [
    {
      "key_id": "b52e0c91d47fa638",
      "public_key": "2Y3nZ1t7oJf0cQm8vH5rLkXw4uBsEa9iTgOqPdRyNjM="
    }
  ],
  "tenant_id": "0193f09a-88b2-7e05-9c44-16d0f7a3b5e1"
}
```
