# EndService

Ends the service at once. Call it when your app stops on purpose.

`gRPC lumora.display.v1.ServiceFeedService/EndService`

Editor or higher · One request, one reply

## Request

| Field | What it is |
|---|---|
| `source_id` string, required | Your own. With another’s, nothing happens and the call succeeds. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/service.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "source_id": "6c0b9f0e-5d0e-4a53-9f8e-2f1a7c3b8d14"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.ServiceFeedService/EndService
```

Proto:

```
message EndServiceRequest { string source_id = 1; }

message EndServiceResponse {}
```
