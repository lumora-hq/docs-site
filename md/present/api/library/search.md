# Search

Looks across songs, presentations, media and plans.

`gRPC lumora.remote.v1.LibraryQueryService/Search`

Any role · One request, one reply

## Request

| Field | What it is |
|---|---|
| `query` string | What was typed. |
| `kinds` list of string | Kinds to look in; empty means all. |
| `limit` uint32 | Most results; 0 means 30. |

## Reply

| Field | What it is |
|---|---|
| `hits` list of SearchHit | Matches. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### SearchHit

One search result.

| Field | What it is |
|---|---|
| `kind` string | “song”, “presentation”, “media” or “plan”. |
| `id` string | Its id. |
| `title` string | Title and a second line. |
| `subtitle` string | A second line for it. |
| `snippet` string | Text around the match, with the matched words between U+E000 and U+E001. |

Swift:

```
import LumoraRemoteClient

let content = ContentService(controller: controller)
let found = try await content.search("grace")
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

val found = controller.search("grace")
```

Proto:

```
message SearchRequest {
  string query = 1;
  repeated string kinds = 2;
  uint32 limit = 3;
}

message SearchResponse {
  repeated SearchHit hits = 1;
}
```
