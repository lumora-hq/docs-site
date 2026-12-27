# PublishPageImage

Sends the picture of one page, when that page’s revision changes. The page must be in the summary the desktop holds (`not-found`).

`gRPC lumora.remote.v1.NotebookService/PublishPageImage`

Any role · One request, one reply

**Check that it is there.** Present offers this when `GetDesktopInfo` lists the capability `notebook-help`.

## Request

| Field | What it is |
|---|---|
| `notebook_id` string | The notebook and the page, as in the summary. |
| `page_id` string | The page, as in the summary. |
| `revision` uint64 | The NotebookPage.revision this is a picture of. A picture older than the one the desktop holds for the page is ignored. |
| `format` ImageFormat | Encoding. JPEG or PNG; unspecified is treated as JPEG. |
| `data` bytes | The encoded picture. At most 512 KiB. |
| `width` uint32 | Its size in pixels. Each from 1 to 4096. |
| `height` uint32 | Its height in pixels, from 1 to 4096. |

## Reply

It has no fields.

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### ImageFormat

The encoding of a picture.

| Value | What it means |
|---|---|
| `IMAGE_FORMAT_UNSPECIFIED` 0 | Not set; treated as JPEG. |
| `IMAGE_FORMAT_JPEG` 1 | JPEG. |
| `IMAGE_FORMAT_PNG` 2 | PNG. |

Proto:

```
message PublishPageImageRequest {
  string notebook_id = 1;
  string page_id = 2;
  uint64 revision = 3;
  ImageFormat format = 4;
  bytes data = 5;
  uint32 width = 6;
  uint32 height = 7;
}

message PublishPageImageResponse {}
```
