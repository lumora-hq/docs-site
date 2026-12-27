# ListPlaylists

Lists the playlists, by name.

`gRPC lumora.display.v1.ContentService/ListPlaylists`

Anyone logged in · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `playlists` list of Playlist | All of them, by name. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

## Types

### Playlist

Layouts that follow each other, again and again.

| Field | What it is |
|---|---|
| `id` string | The playlist’s id. Empty: makes a new one. |
| `name` string, required | What people call it, at most 120 characters. |
| `revision` uint64 | Goes up by one at each change. When you change the playlist, send the one you read. |
| `items` list of PlaylistItem | The layouts in order, at most 200. |
| `updated_at` timestamp | When it was last changed. The server sets it. |

### PlaylistItem

One layout in a playlist.

| Field | What it is |
|---|---|
| `layout_id` string, required | The layout’s id. |
| `duration_ms` uint32, required | How long it stays, from 1,000 (one second) to 86,400,000 (a day). |
| `transition` Transition | How it comes on. |

### Transition

How a layout takes the place of the one before it.

| Value | What it means |
|---|---|
| `TRANSITION_UNSPECIFIED` 0 | As `TRANSITION_CUT`. |
| `TRANSITION_CUT` 1 | At once. |
| `TRANSITION_FADE` 2 | It fades in. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  127.0.0.1:8490 \
  lumora.display.v1.ContentService/ListPlaylists
```

Proto:

```
message ListPlaylistsRequest {}

message ListPlaylistsResponse { repeated Playlist playlists = 1; }
```
