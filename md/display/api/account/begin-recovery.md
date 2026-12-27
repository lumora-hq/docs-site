# BeginRecovery

For someone who can read the server’s own data folder: writes a code for this account to the file `recovery-code` there. The code works for 15 minutes with [UseCode](/display/api/account/use-code).

`gRPC lumora.display.v1.AccountService/BeginRecovery`

No login needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `email` string, required | The account’s email. The answer never says whether there is such an account: if there isn’t, the file is empty. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `RESOURCE_EXHAUSTED`  | More than 10 tries in 15 minutes from this address. Wait. |

Proto:

```
message BeginRecoveryRequest { string email = 1; }

message BeginRecoveryResponse {}
```
