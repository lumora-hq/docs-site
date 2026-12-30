# PublishCanvasPicture

Sends the finished picture of the page. It is a call of its own so that a large picture does not hold up the points of a line. Needs the session’s stream open (`not-offering`).

`gRPC lumora.remote.v1.CanvasService/PublishCanvasPicture`

Any role · One request, one reply

**Check that it is there.** Present offers this when `GetDesktopInfo` lists the capability `canvas`. Ink over the slide needs `canvas-over-slide` too.

## Request

| Field | What it is |
|---|---|
| `page_id` string | The page. |
| `revision` uint64 | Increases with every picture of a stream, from 1. A picture older than the one the desktop has is ignored. |
| `region` CanvasRect | The part of the page it shows. When the part in view has moved since, it is drawn where it belongs until a newer one arrives. |
| `through_stroke` uint64 | Every stroke up to and including this number is in the picture or was given up: the desktop stops drawing their lines as it shows the picture. |
| `format` ImageFormat | Encoding. JPEG or PNG; unspecified is treated as JPEG. |
| `data` bytes | The encoded picture. At most 3 MiB. |
| `width` uint32 | Its size in pixels. Each from 1 to 3840. |
| `height` uint32 | Its height in pixels, from 1 to 3840. |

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

### CanvasRect

A rectangle in page points: origin at the page’s top-left corner, y downwards.

| Field | What it is |
|---|---|
| `x` float | Its left edge. |
| `y` float | Its top edge. |
| `width` float | Its width. |
| `height` float | Its height. |

### ImageFormat

The encoding of a picture.

| Value | What it means |
|---|---|
| `IMAGE_FORMAT_UNSPECIFIED` 0 | Not set; treated as JPEG. |
| `IMAGE_FORMAT_JPEG` 1 | JPEG. |
| `IMAGE_FORMAT_PNG` 2 | PNG. |

Proto:

```
message PublishCanvasPictureRequest {
  string page_id = 1;
  uint64 revision = 2;
  CanvasRect region = 3;
  uint64 through_stroke = 4;
  ImageFormat format = 5;
  bytes data = 6;
  uint32 width = 7;
  uint32 height = 8;
}

message PublishCanvasPictureResponse {}
```
