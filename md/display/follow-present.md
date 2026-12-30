# Follow Lumora Present

Screens can change by themselves with the service, and show the slide that is on in the room.

## Turn it on

**Link the Mac app to Present**

In Lumora Display on a Mac, an editor or an administrator chooses **Lumora Present** at the bottom of the sidebar, then the Present to follow: on the same Mac, on the network, or by its address.

In Present, open Settings › Phones and tablets and choose **Pair a device…**. If both are on one Mac, **Let apps on this Mac connect** must be on, under **Advanced**. Type the code into Display and approve it in Present, as **Viewer**. Display only looks, and can’t control anything there.

**Say what each group shows**

An administrator opens a group, turns on **Follow Lumora Present**, and picks a playlist or the live slides for each part of the service.

**Publish**

The rules and their playlists go to the screens like everything else. Until then, nothing follows.

**Keep the app open**

The Mac app is what tells the screens. It does so while an editor or an administrator is logged in. If it closes, the screens go back to what they usually show within a minute.

## Which rule holds

While an item is on, the screen looks for the first rule whose words are in the item’s title or in the heading above it. Capitals don’t matter. If there is none, the rule for before, during or after holds.

- **Before** begins an hour before the plan’s start, and lasts until something is presented, at most an hour past the start.
- **During** is while Present is presenting.
- **After** is the hour after that.

A plan that starts more than three hours from now, or started more than six hours ago, counts as a rehearsal. Nothing follows it until someone presents.

A rule that can’t be shown is passed over, such as live slides when there is no slide. If none is left, the screen shows what it would without a service. A [message](/display/messages) goes over all of it.

## Live slides, videos and timers

- **Live slides** fill the screen. Black in the room is black here, and clear leaves only the background.
- **Moving backgrounds and videos** play on each screen itself, in step with the room and without sound. The Mac app brings the files of the loaded plan ahead of time. Load the plan early: until a file is there, the screen shows a still picture of the slide.
- **A part of a layout.** Add **Live slide** to show the slide beside other things, such as a clock.
- **A countdown** can count with a timer in Present. In the countdown’s settings, choose **A timer in Lumora Present** and give the timer’s name, or leave it empty for the first that counts down.

A lower third, a page from Lumora Teach and the room’s camera don’t come along.

**Not tried in a real service yet**

This has run on one Mac, with Present’s own server and a made-up church. It hasn’t been tried between two computers, on a Raspberry Pi, or with a church’s own long videos.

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
