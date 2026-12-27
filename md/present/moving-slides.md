# Show slides that move

Play a service’s video backgrounds on a screen of your own, in step with the room. This is how Lumora Display does it.

A picture of a slide is enough until something in it moves. Then Present describes the slide as a stack of layers, and your app plays the videos itself.

## Before you start

Check that `GetDesktopInfo` lists the capability `media-files`. The Viewer role is enough.

## Do it

**Fetch the files ahead**

`Deck.media_files` names every video in the loaded plan. Fetch each with [GetMediaFile](/present/api/slides/get-media-file) when the plan is loaded or the list changes. The hash is the SHA-256 of the file, so check it at the end, and keep the file by it.

**Look for layers**

If `Status.live_layers` is empty, a single picture is all there is: use [GetSlideImage](/present/api/slides/get-slide-image). If not, draw the layers from back to front.

**Draw each layer**

A layer is either a file, which you play, or a part of the slide, which you ask `GetSlideImage` for. A part without its background is a PNG that you can see through.

**Have the next one ready**

`next_layers` is the same for the slide that follows, and `item_parts` lists pictures for the other slides nearby.

## Keep the video in step

`playback` says where the video was at a moment. Move on from there by your own clock while it is `playing`. If `start_generation` changes, it was started again. A layer without `playback` loops by itself.

## Limits

A device can fetch two files at once, and all devices together four. If a transfer breaks off, go on from where it stopped with `offset`.
