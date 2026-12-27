# SavePlaylist

Makes a playlist, or changes one.

`gRPC lumora.display.v1.ContentService/SavePlaylist`

Editor or higher · One request, one reply

**New, or changed.** With an empty `id` this makes a new one. With an `id` it replaces that one whole, and `revision` must be the one you read. If someone changed it since, the answer is `ABORTED`: read it again and make your change there.

**Nothing on a screen changes yet.** Screens show what was published. Call [PublishLayout](/display/api/display/publish-layout) when it is ready.

## Request

| Field | What it is |
|---|---|
| `playlist` Playlist, required | The whole playlist. |

## Reply

| Field | What it is |
|---|---|
| `id` string | The playlist’s id. Empty: makes a new one. |
| `name` string, required | What people call it, at most 120 characters. |
| `revision` uint64 | Goes up by one at each change. When you change the playlist, send the one you read. |
| `items` list of PlaylistItem | The layouts in order, at most 200. |
| `updated_at` timestamp | When it was last changed. The server sets it. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | It has no name, a layout that isn’t here, or a time out of range. |
| `ABORTED`  | Someone changed it since you read it. Read it again and make your change there. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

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
  -d '{
  "playlist": {
    "name": "Sunday morning",
    "items": [
      {
        "layout_id": "0193f0b5-11d4-7a08-8c52-90d6b1e4f201",
        "duration_ms": 20000,
        "transition": "TRANSITION_FADE"
      },
      {
        "layout_id": "0193f0b5-11d4-7a08-8c52-90d6b1e4f202",
        "duration_ms": 15000,
        "transition": "TRANSITION_FADE"
      }
    ]
  }
}' \
  127.0.0.1:8490 \
  lumora.display.v1.ContentService/SavePlaylist
```

Proto:

```
message SavePlaylistRequest { Playlist playlist = 1; }

message Playlist {
  string id = 1;
  string name = 2;
  uint64 revision = 3;
  repeated PlaylistItem items = 4;
  google.protobuf.Timestamp updated_at = 5;
}
```

Reply:

```
{
  "id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e11",
  "name": "Sunday morning",
  "revision": "1",
  "items": [
    {
      "layout_id": "0193f0b5-11d4-7a08-8c52-90d6b1e4f201",
      "duration_ms": 20000,
      "transition": "TRANSITION_FADE"
    },
    {
      "layout_id": "0193f0b5-11d4-7a08-8c52-90d6b1e4f202",
      "duration_ms": 15000,
      "transition": "TRANSITION_FADE"
    }
  ],
  "updated_at": "2026-12-29T16:25:00Z"
}
```
