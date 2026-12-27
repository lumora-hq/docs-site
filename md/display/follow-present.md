# Follow Lumora Present

Screens can change by themselves with the service, and show the slide that is on in the room.

## Turn it on

**Link the Mac app to Present**

In Lumora Display on a Mac, choose **Lumora Present** in the sidebar and pair with it, on the same Mac or on the network. It joins as a viewer, so it can’t control anything there. Keep the app open: it is what tells the screens.

**Say what each group shows**

An administrator opens a group, turns on **Follow Lumora Present**, and picks a playlist or the live slides for each part of the service.

**Publish**

The rules and their playlists go to the screens like everything else. Until then, nothing follows.

## Which rule holds

While an item is on, the screen looks for the first rule whose words are in the item’s title or in the heading above it. Capitals don’t matter. If there is none, the rule for before, during or after holds.

- **Before** begins an hour before the plan’s start, and lasts until something is presented, at most an hour past the start.
- **During** is while Present is presenting.
- **After** is the hour after that.

A rule that can’t be shown is passed over, such as live slides when there is no slide. If none is left, the screen shows what it would without a service. A [message](/display/messages) goes over all of it.

## What the screens are told

The part of the service, the item that is on and its heading, the slide and the next one, whether the room is black or clear, and the timers. A speaker’s notes, messages for the stage and the rest of the plan are never passed on. There is no sound.

A church needs a licence that covers showing song words on more screens, as it does in the room.

## Tell of a service yourself

Any app with an editor’s log-in can do what the Mac app does, for another presenting program.

**Make an id**

A new UUID each time your app starts, as `source_id`. Only one source is heard at a time. A second is refused with `FAILED_PRECONDITION` until the first has been silent for 40 seconds, or until you send `take_over`. Ask the person before you do.

**Say what is on**

Call [PutService](/display/api/service/put-service) with the whole state at every change, and at least every 10 seconds. The server keeps it in memory only.

**Send what is missing**

The reply lists the pictures that the server doesn’t have. Upload them, then call PutService again. The rest was taken already.

**End it**

Call [EndService](/display/api/service/end-service) when you stop on purpose. If your app just goes away, the service ends 40 seconds after it was last heard.

## Send the slides

Pictures and files go by plain HTTP, with an editor’s `cookie` and `origin`. The body is the file, and the answer is `{"sha256": "…"}`.

| Address | For | Takes |
|---|---|---|
| `POST /service/slides` | A picture of a slide, or of one layer | JPEG or PNG, at most 8 MB |
| `POST /service/media` | A background or a video that a slide uses | MP4 with H.264, JPEG or PNG, at most 2 GB |

```bash
curl -X POST -T slide.png \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  http://127.0.0.1:8490/service/slides
```

Always send a still picture of the slide. If something in it moves, send its `layers` as well. A screen draws the layers once it has all their files, and the still picture until then. Name the files early in `files`, the most urgent first, so that the screens have them in time.

Files for services share 20 GB, and are kept apart from the church’s own pictures. One that no service has named for 14 days is deleted.
