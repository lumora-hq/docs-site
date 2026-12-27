# GetChallenge

Gives a screen some bytes to sign, to prove who it is.

`gRPC lumora.display.v1.EnrollmentService/GetChallenge`

No login needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `device_id` string, required | The screen’s own id. |

## Reply

| Field | What it is |
|---|---|
| `challenge` bytes | Good once, for a minute. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/enrollment.proto \
  -d '{
  "device_id": "0193f0e4-2b7c-7c90-9d13-a85e07f6c431"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.EnrollmentService/GetChallenge
```

Proto:

```
message GetChallengeRequest {
  string device_id = 1;
}

message GetChallengeResponse {
  bytes challenge = 1; // good once, for a minute
}
```

Reply:

```
{
  "challenge": "uS4m0e8Yw2cVhKq6bTfLr1xNzJp9oGdAi3tEsRkQvHM="
}
```
