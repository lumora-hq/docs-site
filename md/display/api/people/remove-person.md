# RemovePerson

Removes an account. It can’t be used from then on.

`gRPC lumora.display.v1.PeopleService/RemovePerson`

Administrator · One request, one reply

## Request

| Field | What it is |
|---|---|
| `id` string, required | The account’s id. It can’t be your own. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | You aren’t an administrator, or the `origin` header is missing or another address’s. |
| `FAILED_PRECONDITION`  | It is your own account, or no administrator would be left. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

Proto:

```
message RemovePersonRequest { string id = 1; }

message RemovePersonResponse {}
```
