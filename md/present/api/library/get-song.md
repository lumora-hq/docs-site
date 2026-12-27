# GetSong

Returns a song’s words.

`gRPC lumora.remote.v1.LibraryQueryService/GetSong`

Any role · One request, one reply

## Request

| Field | What it is |
|---|---|
| `song_id` string | The song. |

## Reply

| Field | What it is |
|---|---|
| `title` string | Title. |
| `authors` string | Authors, joined for display. |
| `copyright` string | Copyright line. |
| `sections` list of SongSection | Sections in the order sung by default. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `not-found` NOT_FOUND | There is no such thing here. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### SongSection

One block of a song’s words.

| Field | What it is |
|---|---|
| `label` string | Label, for example “Chorus”. |
| `lyrics` string | The words. |

Swift:

```
import LumoraRemoteClient

let content = ContentService(controller: controller)
let song = try await content.song(id: hit.id)
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

val song = controller.song(hit.id)
```

Proto:

```
message GetSongRequest {
  string song_id = 1;
}

message GetSongResponse {
  string title = 1;
  string authors = 2;
  string copyright = 3;
  repeated SongSection sections = 4;
}
```
