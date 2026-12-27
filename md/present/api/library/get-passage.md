# GetPassage

Returns scripture text. `reference` is what a person types, for example “John 3:16-18”.

`gRPC lumora.remote.v1.LibraryQueryService/GetPassage`

Any role · One request, one reply

## Request

| Field | What it is |
|---|---|
| `reference` string | What was typed. |
| `translation` string | A translation abbreviation; empty means the desktop’s default. |

## Reply

| Field | What it is |
|---|---|
| `display` string | The references written out properly. |
| `translation` string | The translation’s abbreviation. |
| `verses` list of Verse | The verses. |
| `copyright` string | Copyright statement; empty for public domain. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `not-found` NOT_FOUND | There is no such thing here. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### Verse

One verse.

| Field | What it is |
|---|---|
| `reference` string | The reference, for example “John 3:16”. |
| `text` string | The text. |

Swift:

```
import LumoraRemoteClient

let content = ContentService(controller: controller)
let passage = try await content.passage("John 3:16-18")
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

val passage = controller.passage("John 3:16-18")
```

Proto:

```
message GetPassageRequest {
  string reference = 1;
  string translation = 2;
}

message GetPassageResponse {
  string display = 1;
  string translation = 2;
  repeated Verse verses = 3;
  string copyright = 4;
}
```
