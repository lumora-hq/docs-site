# DeletePlaylist

Deletes a playlist that no group or schedule uses.

`gRPC lumora.display.v1.ContentService/DeletePlaylist`

Editor or higher · One request, one reply

## Request

| Field | What it is |
|---|---|
| `id` string, required | The playlist’s id. |

## Reply

It has no fields.

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `FAILED_PRECONDITION`  | Something else uses it. The message says what. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

Proto:

```
message DeletePlaylistRequest { string id = 1; }

message DeletePlaylistResponse {}
```
