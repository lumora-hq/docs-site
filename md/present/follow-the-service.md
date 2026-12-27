# Follow the service

One stream says everything a remote shows. Keep it open, and trust the screen only while it is live.

## Open the stream

Call [WatchStatus](/present/api/status/watch-status) and keep it open. The first message is a whole status, with `snapshot` set and `sequence` 1. After that you get a whole new status each time something changes, and `sequence` goes up by one.

You never have to put pieces together: the newest message is everything.

## Keep it honest

A slide controller that shows something old is worse than one that shows nothing. Three rules keep it right.

**Live means a snapshot, and no gap since**

Only then turn the controls on. If `sequence` skips, or the stream ends for any reason, mark what you show as stale and turn the controls off.

**Start over, don’t catch up**

Connect again, open a new session and a new stream, and take the snapshot whole. If you fell behind, the stream ends with `ABORTED` and `lumora-resync-required`, and the cure is the same.

**Never keep a command for later**

If the network is down, a press does nothing. A slide change that arrives late is worse than none.

Ping the connection every 10 seconds while the stream is open, so that you notice soon when it is gone.

![The Lumora remote on an iPhone: it says Connected, and shows the live slide, the next one and buttons below.](/shots/present/remote-live.webp)

## Send a command

A command says two things besides what it does:

- `command_id`, a new UUID. If the reply is lost and you retry **on the same connection**, Present answers with the first result and does nothing twice.
- `instance_id`, from the status the person was looking at. If Present was started again since, the command is refused with `stale-instance`.

The reply means that Present took it. When the stream reaches the reply’s `sequence`, the status has its effect.

## Show pictures of the slides

Each slide in the status has a `content_hash`. Ask for its picture with [GetSlideImage](/present/api/slides/get-slide-image), and keep it by that hash: the same hash is always the same picture.

## Run timers yourself

A running timer isn’t sent every second. It says what it showed (`value_ms`) and when (`at`), and you count on from there by your own clock.
