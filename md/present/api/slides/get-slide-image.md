# GetSlideImage

Returns a picture of a slide of the loaded deck, or of a plan item’s slide, drawn by the desktop’s own renderer.

`gRPC lumora.remote.v1.SlideImageService/GetSlideImage`

Any role · One request, one reply

## Request

| Field | What it is |
|---|---|
| `content_hash` string | The slide’s `content_hash`, from a SlideSummary or a plan item. |
| `width` uint32 | Width in pixels; the height follows the canvas. At most 1920. |
| `format` ImageFormat | Encoding. |
| `part` SlidePart | Only this part of the slide. Its `content_hash` may be left empty; when it is set it must be the request’s. A part without its background is always a PNG. A desktop released before this field sends the whole slide: ask only for the parts that `Status.live_layers` and `Status.next_layers` name. |

## Reply

| Field | What it is |
|---|---|
| `data` bytes | The encoded picture. |
| `width` uint32 | Its size in pixels. |
| `height` uint32 | Its height in pixels. |
| `format` ImageFormat | Encoding. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `not-found` NOT_FOUND | There is no such thing here. |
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

### SlidePart

A run of a slide’s elements, drawn by the desktop: a picture to ask [GetSlideImage](/present/api/slides/get-slide-image) for.

| Field | What it is |
|---|---|
| `content_hash` string | The slide’s `content_hash`. |
| `first_element` uint32 | The first element, from 0 at the back, and how many. |
| `element_count` uint32 | How many elements, from the first. |
| `with_background` bool | Whether the slide’s own background is drawn behind them. Without it the picture is transparent where nothing is drawn. |

Swift:

```
import LumoraRemoteClient

let content = ContentService(controller: controller)
let picture = try await content.slideImage(
  contentHash: slide.contentHash, width: 960)
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

val picture = controller.slideImage(slide.contentHash, widthPx = 960)
```

Proto:

```
message GetSlideImageRequest {
  string content_hash = 1;
  uint32 width = 2;
  ImageFormat format = 3;
  SlidePart part = 4;
}

message GetSlideImageResponse {
  bytes data = 1;
  uint32 width = 2;
  uint32 height = 3;
  ImageFormat format = 4;
}
```
