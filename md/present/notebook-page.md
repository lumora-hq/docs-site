# Show a page someone writes on

Put a handwritten page on the room’s screens, line by line as the pen moves. This is how Lumora Teach does it.

## Before you start

Check that `GetDesktopInfo` lists the capability `canvas`. The Viewer role is enough: the page only goes on the screens when someone at the Mac puts it there.

## Do it

**Offer the page**

Open [StreamCanvas](/present/api/canvas/stream-canvas) and send `offer` at once, with the page’s title. A stream without one ends after 10 seconds. The page now shows in Present’s list.

**Wait until it is on**

Send nothing until a message says `on_screen`. Each time that turns true, start from nothing: send the page, then its picture, then what changes.

**Send the pen’s points as they come**

Put new points in an update right away, on a connection with `TCP_NODELAY`. If your side is behind, send the newest state next, from the first point not sent yet.

**Send a picture after each stroke**

A finished stroke stays a plain line until a picture has it. Send one soon with [PublishCanvasPicture](/present/api/canvas/publish-canvas-picture), and say in `through_stroke` which strokes it holds.

![Present’s Production panel: under Speaker’s page it says that Pastor’s iPad offers its page, with a button, Show on screens.](/shots/present/page-offered.webp)

To take the page back, end your side of the stream.

## If the stream breaks

The screens keep the last page while you reconnect. Open a new stream at once and start from nothing. After `lumora-resync-required` do the same: some points would have been lost.

## Limits

| What | At most |
|---|---|
| An update | 64 KiB, with 16 strokes and 4096 points |
| Updates | 240 a second, after a first 1200 |
| A stroke | 20,000 points |
| A picture | 3 MiB and 3840 pixels a side, JPEG or PNG |
| Pictures | 15 a second, after a first 10 |
| Strokes waiting for a picture | 32 |
| Devices offering a page | 4 |

## Let the booth help

A device can also tell the producer which notebook it has open, and carry out small changes for a speaker who is busy. That is a stream of its own: [WatchNotebookRequests](/present/api/notebooks/watch-notebook-requests).
