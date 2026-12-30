# StreamCanvas

Offers the device’s page and, while it is on screen, carries what changes on it. The page is offered for as long as the stream is open.

`gRPC lumora.remote.v1.CanvasService/StreamCanvas`

Any role · A stream both ways

**Check that it is there.** Present offers this when `GetDesktopInfo` lists the capability `canvas`. Ink over the slide needs `canvas-over-slide` too.

## Request

| Field | What it is |
|---|---|
| `offer` CanvasOffer, one of these | First, and again when the title changes. |
| `update` CanvasUpdate, one of these | What changed. |

## Reply

| Field | What it is |
|---|---|
| `on_screen` bool | Whether the page is on the desktop’s outputs. While it is true the device sends its page, and tells the speaker. |
| `picture_width` uint32 | The largest picture that is of use, in pixels: the desktop’s canvas or its sharpest output. 0 means the device chooses. |
| `picture_height` uint32 | The height of the largest picture that is of use, in pixels. 0 means the device chooses. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### CanvasOffer

Says what is offered.

| Field | What it is |
|---|---|
| `title` string | What the producer reads beside the device’s name, for example the notebook’s title. At most 200 characters. |
| `over_slide` bool | What is offered is ink over the desktop’s own slides, not a page of the device’s. Only for a desktop with the capability “canvas-over-slide”. The same in every offer of a stream. |

### CanvasUpdate

What changed. A part that is absent has not changed.

| Field | What it is |
|---|---|
| `number` uint64 | Increases by one with each update of a stream, from 1. |
| `page` CanvasPage | The page, when it or the part in view changed. The first update after `on_screen` turns true has it. |
| `strokes` list of CanvasStroke | Strokes in progress that changed. |
| `pointer` CanvasPointer | The pointer, when it moved, began or stopped. |
| `plain` CanvasColor | One flat colour in place of the page, for measuring how long a change takes to reach the screen. It stays until an update with `page`. Not over a slide. |
| `device_us` uint64 | When the newest thing in this update happened, in microseconds on the device’s own steady clock. The desktop does not read it: it is passed on so that a test on one machine can measure the way through. |

### CanvasPage

The page the room is looking at and which part of it.

| Field | What it is |
|---|---|
| `page_id` string | The device’s own id for the page. At most 128 bytes. |
| `visible` CanvasRect | The part of the page in view. The desktop fits it inside the output with black around it, and draws nothing outside it. |
| `paper` CanvasColor | The paper’s colour, for what no picture covers yet. |
| `covers` list of CanvasRect | Where the page is covered. The covers themselves are in the picture; the line in progress is not drawn inside them. |
| `slide` CanvasSlide | The slide it is ink on: required when the offer is `over_slide`, and not allowed otherwise. `paper` and `covers` then mean nothing. Another slide is another page, with a `page_id` of its own. |

### CanvasStroke

What changed about one stroke in progress.

| Field | What it is |
|---|---|
| `stroke` uint64 | The stroke. From 1, and increasing within a stream. |
| `page_id` string | The page it is on. |
| `color` CanvasColor | Its colour, alpha included, and its width in page points. The desktop draws a plain smooth line with round ends. Sent with the first points; a later message may leave them out. |
| `width` float | The line’s width, in page points. |
| `from_point` uint32 | Where `points` begin in the stroke: the points from here on are replaced. 0 for the first. Never more than the desktop has been sent. |
| `points` list of float | Points in page points: x, y, x, y. |
| `predicted` list of float | Where the pencil is likely to be next, after `points`: x, y, x, y. A guess to hide some of the delay. Each message replaces all of it, so none in a message means none. |
| `ended` bool | The pencil has lifted. The line stays until a picture has it. |
| `given_up` bool | The stroke will not become ink: take it away. |

### CanvasPointer

The speaker’s laser pointer.

| Field | What it is |
|---|---|
| `pointing` bool | Whether it is pointing. When false the dot fades out where it was. |
| `x` float | Where, in page points. |
| `y` float | How far down, in page points. |
| `color` CanvasColor | How it looks: colour, width of the dot in page points, and whether it leaves a fading tail. |
| `size` float | The dot’s width, in page points. |
| `tail` bool | Whether it leaves a fading tail. |

### CanvasColor

A colour in sRGB, each part from 0 to 1.

| Field | What it is |
|---|---|
| `red` float | Red. |
| `green` float | Green. |
| `blue` float | Blue. |
| `alpha` float | How solid it is: 0 can’t be seen. |

### CanvasRect

A rectangle in page points: origin at the page’s top-left corner, y downwards.

| Field | What it is |
|---|---|
| `x` float | Its left edge. |
| `y` float | Its top edge. |
| `width` float | Its width. |
| `height` float | Its height. |

### CanvasSlide

Names the slide that ink is drawn on, as the status stream does (SlideSummary).

| Field | What it is |
|---|---|
| `slide_id` string | The slide. At most 128 bytes. |
| `content_hash` string | What it looks like. At most 128 bytes. A slide that was edited is another slide: the ink would not lie where it did. |

Proto:

```
message StreamCanvasRequest {
  oneof message {
    CanvasOffer offer = 1;
    CanvasUpdate update = 2;
  }
}

message StreamCanvasResponse {
  bool on_screen = 1;
  uint32 picture_width = 2;
  uint32 picture_height = 3;
}
```
