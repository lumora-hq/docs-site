# GetService

Reads what is on in the service, and who tells of it.

`gRPC lumora.display.v1.ServiceFeedService/GetService`

Anyone logged in · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `source_name` string | Who tells of it. Empty: nobody. |
| `source_id` string | Their id. |
| `state` ServiceState | What they last said. |
| `heard_at` timestamp | When they said it. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

## Types

### ServiceState

What is on in a service. Never put a speaker’s notes, a message for the stage or the rest of the order of service in it.

| Field | What it is |
|---|---|
| `phase` ServicePhase | Where the service is. |
| `item` ServiceItem | What is on. Absent: nothing is. Only during the service. |
| `slide` ServiceSlide | The slide that is on. Absent: none, or its picture isn’t here yet. |
| `next` ServiceSlide | The next slide, for the screens to fetch ahead. |
| `black` bool | The screens in the room are black. |
| `clear` bool | The screens in the room show no words. |
| `timers` list of ServiceTimer | The service’s timers, at most 20. |
| `layers` list of ServiceLayer | The slide as layers, back to front, when something in it moves. At most 12. Empty: `slide` is all of it. A screen that doesn’t have all the files draws `slide` instead, so always send that too. |
| `next_layers` list of ServiceLayer | The same for the next slide. |
| `files` list of ServiceFile | The files that the plan’s slides use, for the screens to fetch ahead. The most urgent first, at most 200. |
| `ahead` list of ServiceSlide | Pictures of the item’s other slides, for when someone jumps to one. The most likely first, at most 96. Leave `text` empty. |

### ServicePhase

Where a service is.

| Value | What it means |
|---|---|
| `SERVICE_PHASE_UNSPECIFIED` 0 | There is no service. |
| `SERVICE_PHASE_BEFORE` 1 | It starts soon. |
| `SERVICE_PHASE_DURING` 2 | It is on. |
| `SERVICE_PHASE_AFTER` 3 | It has just ended. |

### ServiceItem

An item of the order of service.

| Field | What it is |
|---|---|
| `title` string | As “Amazing Grace”. |
| `heading` string | The heading above it. Empty: none. |

### ServiceSlide

A picture of a slide. Upload it first, with `POST /service/slides`.

| Field | What it is |
|---|---|
| `sha256` string, required | The SHA-256 of the picture, as the upload answered. |
| `mime` string | The server fills this in. |
| `text` string | The words on it, for someone who can’t see it. |

### ServiceTimer

A timer of the service.

| Field | What it is |
|---|---|
| `name` string | As “Service starts”. A countdown in a layout names it. |
| `running` bool | Whether it runs. |
| `counts_down` bool | Down to nothing, or up from it. |
| `value_ms` int64 | What was left at `at`, below 0 once it is over, or what had passed. Send what holds at the moment you call. |
| `at` timestamp | The server fills this in, by its own clock. |

### ServiceLayer

One layer of a slide, a picture or a video. There is never any sound.

| Field | What it is |
|---|---|
| `picture` ServiceSlide, one of these | A picture, transparent where nothing is drawn. Upload it as a slide is. |
| `media` ServiceMedia, one of these | A file that the screen draws itself. |

### ServiceFile

A file that layers use. Upload it first, with `POST /service/media`.

| Field | What it is |
|---|---|
| `sha256` string, required | The SHA-256 of the file, as the upload answered. |
| `size` uint64 | The server fills this in. |
| `mime` string | The server fills this in. |

### ServiceMedia

A picture or a video that a screen fetched ahead and draws itself.

| Field | What it is |
|---|---|
| `sha256` string, required | One of `ServiceState.files`. |
| `video` bool | Whether it is a video. |
| `frame` ServiceFrame | Where on the slide. Absent: all of it. |
| `fit` MediaFit | How it fills its place. |
| `stretch` bool | Stretches it to its place, whatever `fit` says. |
| `dim` float | How much black is over it: 0 is none, 1 is all black. |
| `opacity` float, one of these | 0 to 1. Absent: 1. |
| `looping` bool | Begins again at its end. |
| `playback` ServicePlayback | Where the video is, so that screens keep step. Absent: it just plays. |

### ServiceFrame

A place on the slide, in parts of its width and height from 0 to 1, from the top left.

| Field | What it is |
|---|---|
| `x` float | From the left. |
| `y` float | From the top. |
| `width` float | How wide. |
| `height` float | How tall. |

### MediaFit

How a picture fills a place of another shape.

| Value | What it means |
|---|---|
| `MEDIA_FIT_UNSPECIFIED` 0 | As `MEDIA_FIT_COVER`, unless a field says otherwise. |
| `MEDIA_FIT_COVER` 1 | Fills the place. What sticks out is cut off. |
| `MEDIA_FIT_CONTAIN` 2 | Shows the whole picture, with room around it. |

### ServicePlayback

Where a video is.

| Field | What it is |
|---|---|
| `playing` bool | Whether it runs. |
| `position_ms` int64 | Where it was at `at`. Send what holds at the moment you call. |
| `at` timestamp | The server fills this in, by its own clock. |
| `start` uint64 | Send another number when the video begins afresh. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/service.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  127.0.0.1:8490 \
  lumora.display.v1.ServiceFeedService/GetService
```

Proto:

```
message GetServiceRequest {}

message GetServiceResponse {
  string source_name = 1; // empty: nobody is linked
  string source_id = 2;
  ServiceState state = 3;
  google.protobuf.Timestamp heard_at = 4;
}
```

Reply:

```
{
  "source_name": "Sound desk Mac",
  "source_id": "6c0b9f0e-5d0e-4a53-9f8e-2f1a7c3b8d14",
  "state": {
    "phase": "SERVICE_PHASE_DURING",
    "item": {
      "title": "Amazing Grace",
      "heading": "Worship"
    },
    "slide": {
      "sha256": "9b1d7e4f20c36a8851f2e3d4c5b6a7980f1e2d3c4b5a69788796a5b4c3d2e1f0",
      "text": "Amazing grace"
    },
    "timers": [
      {
        "name": "Sermon",
        "running": true,
        "counts_down": true,
        "value_ms": "1500000"
      }
    ]
  },
  "heard_at": "2027-01-03T15:10:04Z"
}
```
