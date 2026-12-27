# GetMediaFile

Sends a file that a slide of the loaded deck draws as a moving layer, or the background media: one of `Deck.media_files`, for a device that plays it itself. Any other hash is NOT_FOUND. Its bytes are the file’s as it was imported, so not every device can play every file.

`gRPC lumora.remote.v1.SlideImageService/GetMediaFile`

Any role · One request, a stream of replies

**Check that it is there.** Present offers this when `GetDesktopInfo` lists the capability `media-files`.

## Request

| Field | What it is |
|---|---|
| `content_hash` string | The file. |
| `offset` uint64 | Where to go on from, in bytes, after a transfer that broke off. |

## Reply

| Field | What it is |
|---|---|
| `size_bytes` uint64 | The whole file’s size in bytes, in the first message. |
| `data` bytes | The next bytes. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `rate-limited` RESOURCE_EXHAUSTED | Two files at once for a device, and four in all. Wait for one to finish. |
| `not-found` NOT_FOUND | There is no such thing here. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

Proto:

```
message GetMediaFileRequest {
  string content_hash = 1;
  uint64 offset = 2;
}

message GetMediaFileResponse {
  uint64 size_bytes = 1;
  bytes data = 2;
}
```
