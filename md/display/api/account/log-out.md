# LogOut

Ends this log-in.

`gRPC lumora.display.v1.AccountService/LogOut`

No login needed · One request, one reply

## Request

It has no fields.

## Reply

It has no fields.

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  127.0.0.1:8490 \
  lumora.display.v1.AccountService/LogOut
```

Proto:

```
message LogOutRequest {}

message LogOutResponse {}
```
