# WatchStatus

Sends a snapshot first, then a new whole status each time something changes, with `sequence` increasing by one. A client that falls behind has its stream ended with ABORTED and the trailing key `lumora-resync-required`; it subscribes again. Keeping this stream open also keeps the operator lease, if the device holds it.

`gRPC lumora.remote.v1.RemoteStatusService/WatchStatus`

Any role · One request, a stream of replies

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `instance_id` string | Identifies the desktop run. A change means the desktop restarted: the client takes the new status whole and re-checks its session. |
| `sequence` uint64 | Position in this stream, from 1 with the snapshot. |
| `status` Status | The whole status. |
| `snapshot` bool | Whether this is the first message of the stream. |
| `committed_at` timestamp | When the desktop committed this state. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `lumora-resync-required` ABORTED | The app fell behind. Mark what it shows as stale and open the stream again. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### Status

Everything a remote shows.

| Field | What it is |
|---|---|
| `status` PresentationStatus | Where the presentation is. |
| `deck` Deck | The loaded deck. Absent when none is loaded. |
| `live` SlideSummary | The live slide. Absent when nothing is live. It may be a slide that is no longer in the deck, held on the outputs until the operator moves on; then `live_held` is set. |
| `next` SlideSummary | The slide that comes next. Absent when there is none. |
| `live_held` bool | Whether the live slide was changed or removed in the plan while live. |
| `black` bool | Whether the outputs are black. |
| `clear` bool | Whether only the background shows. |
| `frozen` bool | Whether the outputs are holding their picture. |
| `stage_message` string | The message on the stage displays. Empty when there is none. |
| `audience_message` string | The message shown to the room. Empty when there is none. |
| `outputs` list of OutputSummary | Outputs and their health. |
| `timers` list of TimerSummary | Timers. |
| `media` MediaSummary | Live media. |
| `lease_holder` string | The name of the device that has control, if any. |
| `lease_is_mine` bool | Whether that device is this one. |
| `role` Role | The role this device has now (it can change while connected). |
| `desktop_available` bool | Whether the desktop’s core is answering the gateway. When false the status is the last known one and commands are refused. |
| `recovery_pending` bool | Whether a recovery question is waiting on the desktop after a restart; commands are refused until it is answered there. |
| `device_message` string | The message the desktop’s operator addressed to this device alone; empty when none. Other devices do not get it and are not told of it. It is kept and cleared as `stage_message` is, which goes to everyone on the platform and may be shown at the same time; a device that shows both puts this one first. Empty from a desktop released before this field. |
| `live_layers` list of SlideLayer | The live slide as layers, back to front, when a single picture of it would not do: a video is behind it or in it, or the operator has set background media. Empty otherwise, and then [GetSlideImage](/present/api/slides/get-slide-image) of `live` is what the room sees. Without the overrides, the lower third, the audience message and a canvas. Empty from a desktop released before this field. |
| `next_layers` list of SlideLayer | The same for the next slide, to have ready. |
| `item_parts` list of SlidePart | The pictures that the layers of the live item’s other slides would have, to have ready when the operator goes to one of them out of turn: the nearest to the live slide first, each once, at most 48. Not those that `live_layers` and `next_layers` name. Empty when none of those slides has layers. |

### PresentationStatus

Where the presentation is.

| Value | What it means |
|---|---|
| `PRESENTATION_STATUS_UNSPECIFIED` 0 | Not set. |
| `PRESENTATION_STATUS_IDLE` 1 | Nothing is being presented. |
| `PRESENTATION_STATUS_PREPARING` 2 | Starting. |
| `PRESENTATION_STATUS_LIVE` 3 | A slide is live. |
| `PRESENTATION_STATUS_PAUSED` 4 | Frozen. |
| `PRESENTATION_STATUS_STOPPING` 5 | Stopping. |

### Deck

The loaded deck, as a remote sees it.

| Field | What it is |
|---|---|
| `deck_id` string | The deck. |
| `revision` uint64 | Its revision; it increases when the plan behind it is edited. |
| `plan_id` string | The plan it was built from, if any, and its title. The desktop also puts the title of a deck that is not a plan’s in plan_title; read title for it. |
| `plan_title` string | The title of that plan. For a deck that isn’t a plan’s, read `title`. |
| `items` list of DeckItemSummary | Items in order. |
| `aspect_ratio` float | Canvas aspect ratio, width over height, for drawing placeholders. |
| `title` string | The deck’s own title, as the desktop shows it. For a plan’s deck it is the plan’s title, the same as plan_title. For any other deck, such as one loaded from a fixture file, it is the title that deck was given, which may be empty. Empty from a desktop released before this field. |
| `media_files` list of MediaFile | The pictures and videos that slides of the deck have as moving layers, and the background media the operator has set, each once: what a device that plays them itself fetches ahead with [GetMediaFile](/present/api/slides/get-media-file). Empty from a desktop released before this field (capability “media-files”). |

### SlideSummary

What a remote shows of a slide without its picture.

| Field | What it is |
|---|---|
| `slide_id` string | The slide. |
| `label` string | Its label, for example “Verse 2”. |
| `item_id` string | The item it belongs to. |
| `item_title` string | The item’s title, for example “Amazing Grace”. |
| `text` string | The words on the slide, line by line, as plain text. |
| `notes` string | Speaker notes. |
| `position` uint32 | Position in its item, from 1, and the item’s slide count. |
| `item_slide_count` uint32 | How many slides its item has. |
| `content_hash` string | Identifies the picture for [SlideImageService.GetSlideImage](/present/api/slides/get-slide-image); equal hashes look the same. |

### OutputSummary

One output and its health.

| Field | What it is |
|---|---|
| `output_id` string | The output. |
| `name` string | Display or destination name, for example “Projector”. |
| `role` string | What it is for: “audience”, “stage”, “confidence”, “broadcast”. |
| `healthy` bool | Whether it is showing what it should. |

### TimerSummary

One timer.

| Field | What it is |
|---|---|
| `timer_id` string | The timer. |
| `name` string | Its name, for example “Sermon”. |
| `running` bool | Whether it is running. |
| `value_ms` int64 | Milliseconds left for a countdown (negative once over), or elapsed for a count-up, at `at`. |
| `at` timestamp | When `value_ms` was true. A running timer moves on from here by the client’s own clock. |
| `counts_down` bool | Whether it counts down. |
| `total_ms` int64 | For a countdown of a set length: that length in milliseconds, for drawing progress. 0 for a count-up and for a countdown to a time of day. |

### MediaSummary

The media that is live, if any.

| Field | What it is |
|---|---|
| `title` string | Title of the media. |
| `playing` bool | Whether it is playing. |
| `position_ms` int64 | Position in milliseconds at `at`. |
| `at` timestamp | When `position_ms` was true. |
| `duration_ms` int64 | Length in milliseconds; 0 when unknown. |
| `looping` bool | Whether it loops. |

### Role

What a device may do.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Not set. |
| `ROLE_VIEWER` 1 | See the current and next slide and the output’s health; no commands. |
| `ROLE_PRESENTER` 2 | Move through slides and control approved live content. |
| `ROLE_OPERATOR` 3 | Presenter, plus black, clear, freeze, media and output controls. |
| `ROLE_PRODUCER` 4 | Operator, plus changing the order of service and live content. |
| `ROLE_ADMINISTRATOR` 5 | Everything, including taking over the lease from another device. |

### SlideLayer

One layer of a slide as the room sees it.

| Field | What it is |
|---|---|
| `part` SlidePart, one of these | Drawn by the desktop. |
| `media` MediaLayer, one of these | Played or drawn by the device. |

### SlidePart

A run of a slide’s elements, drawn by the desktop: a picture to ask [GetSlideImage](/present/api/slides/get-slide-image) for.

| Field | What it is |
|---|---|
| `content_hash` string | The slide’s `content_hash`. |
| `first_element` uint32 | The first element, from 0 at the back, and how many. |
| `element_count` uint32 | How many elements, from the first. |
| `with_background` bool | Whether the slide’s own background is drawn behind them. Without it the picture is transparent where nothing is drawn. |

### DeckItemSummary

One item of the loaded deck.

| Field | What it is |
|---|---|
| `item_id` string | The item, as in the plan. |
| `title` string | Title. |
| `kind` string | What it is: “song”, “scripture”, “presentation”, “media”, or another word a newer desktop may add. |
| `slides` list of SlideSummary | Its slides, in order. |
| `song_id` string | The song it shows, for [GetSong](/present/api/library/get-song); empty when it is not a song. |
| `scripture_reference` string | For a reading: the passage written out as the desktop shows it, for example “John 3:16-18”, for [GetPassage](/present/api/library/get-passage). Empty otherwise. |
| `translation` string | For a reading: the translation’s abbreviation, for example “KJV”. Empty otherwise. |

### MediaFile

A file that a layer draws, as the desktop keeps it.

| Field | What it is |
|---|---|
| `content_hash` string | Lowercase hex SHA-256 of its bytes; [GetMediaFile](/present/api/slides/get-media-file) takes it. |
| `size_bytes` uint64 | Size in bytes. |
| `video` bool | Whether it is a video; otherwise it is a picture (PNG or JPEG). |

### MediaLayer

A picture or a video that a device draws itself.

| Field | What it is |
|---|---|
| `content_hash` string | The file, for [GetMediaFile](/present/api/slides/get-media-file). |
| `video` bool | Whether it is a video. |
| `frame` LayerFrame | Where it is on the canvas. Absent means all of it. |
| `fit` LayerFit | How it is fitted to the frame. |
| `dim` float | Black over it to keep words readable: 0 none, 1 black. |
| `opacity` float, one of these | How opaque it is, 0 to 1. Absent means 1. |
| `looping` bool | Whether the video starts again at its end. |
| `playback` LayerPlayback | Where the video is. Absent when the desktop does not follow it, such as a background behind a slide with a video of its own: it plays freely. |

### LayerFrame

A rectangle in parts of the canvas, 0 to 1, from the top left. It can reach outside the canvas, which clips it.

| Field | What it is |
|---|---|
| `x` float | Its left edge. |
| `y` float | Its top edge. |
| `width` float | Its width. |
| `height` float | Its height. |

### LayerFit

How a layer’s media is fitted to its frame.

| Value | What it means |
|---|---|
| `LAYER_FIT_UNSPECIFIED` 0 | Not set; treated as LAYER_FIT_FILL. |
| `LAYER_FIT_FILL` 1 | Cover the frame, cropping what overflows. |
| `LAYER_FIT_FIT` 2 | Fit inside the frame, leaving what is behind to be seen. |
| `LAYER_FIT_STRETCH` 3 | Stretch to the frame. |

### LayerPlayback

Where a layer’s video is.

| Field | What it is |
|---|---|
| `playing` bool | Whether it is playing. |
| `position_ms` int64 | Position in milliseconds at `at`. |
| `at` timestamp | When `position_ms` was true. |
| `start_generation` uint64 | Increases each time the media starts afresh, within one desktop run. |

Swift:

```
import LumoraRemoteClient

await controller.start()
for await event in controller.events {
  if case .status(let update, _) = event {
    show(update)
  }
}
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

controller.start()
controller.state.collect { state -> show(state) }
```

Proto:

```
message WatchStatusRequest {}

message WatchStatusResponse {
  string instance_id = 1;
  uint64 sequence = 2;
  Status status = 3;
  bool snapshot = 4;
  google.protobuf.Timestamp committed_at = 5;
}
```
