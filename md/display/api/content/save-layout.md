# SaveLayout

Makes a layout, or changes one.

`gRPC lumora.display.v1.ContentService/SaveLayout`

Editor or higher · One request, one reply

**New, or changed.** With an empty `id` this makes a new one. With an `id` it replaces that one whole, and `revision` must be the one you read. If someone changed it since, the answer is `ABORTED`: read it again and make your change there.

**Nothing on a screen changes yet.** Screens show what was published. Call [PublishLayout](/display/api/display/publish-layout) when it is ready.

## Request

| Field | What it is |
|---|---|
| `layout` Layout, required | The whole layout. |

## Reply

| Field | What it is |
|---|---|
| `id` string | The layout’s id. Empty: makes a new one. |
| `name` string, required | What people call it, at most 120 characters. |
| `revision` uint64 | Goes up by one at each change. When you change the layout, send the one you read. |
| `visibility` Visibility, required | Who may see it. It can be shown only on screens for the same people or fewer. |
| `document` LayoutDocument, required | What is in it. |
| `updated_at` timestamp | When it was last changed. The server sets it. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | Something in it isn’t allowed. The message names up to three things. |
| `ABORTED`  | Someone changed it since you read it. Read it again and make your change there. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

## Types

### Layout

One picture on a screen, made of parts.

| Field | What it is |
|---|---|
| `id` string | The layout’s id. Empty: makes a new one. |
| `name` string, required | What people call it, at most 120 characters. |
| `revision` uint64 | Goes up by one at each change. When you change the layout, send the one you read. |
| `visibility` Visibility, required | Who may see it. It can be shown only on screens for the same people or fewer. |
| `document` LayoutDocument, required | What is in it. |
| `updated_at` timestamp | When it was last changed. The server sets it. |

### Visibility

Who may see something: a layout, or a group’s screens.

| Value | What it means |
|---|---|
| `VISIBILITY_UNSPECIFIED` 0 | Not allowed. |
| `VISIBILITY_PUBLIC` 1 | Everyone who comes in. |
| `VISIBILITY_STAFF` 2 | Staff and volunteers. |
| `VISIBILITY_PRIVATE` 3 | Only the few it is meant for. |

### LayoutDocument

The parts of a layout, and what is behind them.

| Field | What it is |
|---|---|
| `components` list of Component | The parts, at most 60. The first is the furthest back. |
| `background` ColorToken | The colour behind everything. |

### Component

One part of a layout.

| Field | What it is |
|---|---|
| `id` string, required | A name for it that no other part of this layout has. |
| `name` string | What people call it in the editor. |
| `landscape` Frame, required | Where it is on a wide screen. |
| `portrait` Frame, one of these | Where it is on an upright screen. Absent: it is worked out from `landscape`. |
| `hidden_in_landscape` bool | Leaves it out on wide screens. |
| `hidden_in_portrait` bool | Leaves it out on upright screens. |
| `text` TextComponent, one of these | Words. |
| `image` ImageComponent, one of these | A picture. |
| `video` VideoComponent, one of these | A video. |
| `qr` QrComponent, one of these | A QR code. |
| `countdown` CountdownComponent, one of these | Counts down to a moment. |
| `clock` ClockComponent, one of these | The time. |
| `service_slide` ServiceSlideComponent, one of these | The slide that is on in Lumora Present. |

### ColorToken

One of the church’s own colours, by what it is for.

| Value | What it means |
|---|---|
| `COLOR_TOKEN_UNSPECIFIED` 0 | The usual one: the text colour for words, the background colour behind a layout. |
| `COLOR_TOKEN_BACKGROUND` 1 | `Brand.background`. |
| `COLOR_TOKEN_SURFACE` 2 | `Brand.surface`. |
| `COLOR_TOKEN_TEXT` 3 | `Brand.text`. |
| `COLOR_TOKEN_MUTED` 4 | `Brand.muted`. |
| `COLOR_TOKEN_ACCENT` 5 | `Brand.accent`. |
| `COLOR_TOKEN_ON_ACCENT` 6 | `Brand.on_accent`. |

### Frame

A place on the grid. A wide screen is 48 columns by 27 rows, and an upright one 27 by 48, so a cell is square on a 16:9 screen. On another shape the cells stretch.

| Field | What it is |
|---|---|
| `column` uint32 | From the left, counted from 0. |
| `row` uint32 | From the top, counted from 0. |
| `columns` uint32 | How wide it is, at least 1. |
| `rows` uint32 | How tall it is, at least 1. |

### TextComponent

Words.

| Field | What it is |
|---|---|
| `text` string | The words, at most 2,000 characters. |
| `role` TextRole | How large they are, and in which font. |
| `align` HorizontalAlign | Left, middle or right. |
| `vertical_align` VerticalAlign | Top, middle or bottom. |
| `color` ColorToken | The colour of the words. |
| `ground` ColorToken | The colour behind them. Unspecified: none, so what is behind shows through. |

### ImageComponent

A picture.

| Field | What it is |
|---|---|
| `asset_id` string, required | The picture’s id. |
| `fit` MediaFit | How it fills its place. |
| `focal_point` FocalPoint | What to keep when it is cut. Absent: the middle. |
| `alt` string | What is in it, in words. |

### VideoComponent

A video. It is always silent.

| Field | What it is |
|---|---|
| `asset_id` string, required | The video’s id. |
| `fit` MediaFit | How it fills its place. |
| `focal_point` FocalPoint | What to keep when it is cut. Absent: the middle. |
| `alt` string | What is in it, in words. |

### QrComponent

A QR code for people’s phones.

| Field | What it is |
|---|---|
| `url` string, required | The address it opens. It must begin with `https://`, and have at most 1,000 characters. |
| `label` string | Words beside it. |

### CountdownComponent

Counts down to a moment, to the next of a weekly time, or with a timer of the running service.

| Field | What it is |
|---|---|
| `at` timestamp, one of these | A moment. |
| `weekly` Weekly, one of these | The same time each week, in the group’s time zone. |
| `service_timer` string, one of these | The name of one of Lumora Present’s timers. Empty: the first that counts down. Nothing is shown while there is none. |
| `label` string | Words beside it. |
| `finished_text` string | Shown once the time has come, for an hour when it is weekly. Empty: the countdown goes away. |
| `color` ColorToken | The colour of the numbers. |
| `align` HorizontalAlign | Left, middle or right. |

### ClockComponent

The time, in the group’s time zone.

| Field | What it is |
|---|---|
| `twenty_four_hour` bool | 18:30 rather than 6:30 PM. |
| `show_date` bool | Shows the date as well. |
| `color` ColorToken | The colour of the numbers. |
| `align` HorizontalAlign | Left, middle or right. |

### ServiceSlideComponent

The slide that is on in the running service. Nothing is drawn while there is none.

| Field | What it is |
|---|---|
| `fit` MediaFit | How it fills its place. Unspecified: `MEDIA_FIT_CONTAIN`, so no words are cut off. |

### TextRole

What the words are for, from the largest to the smallest.

| Value | What it means |
|---|---|
| `TEXT_ROLE_UNSPECIFIED` 0 | As for ordinary words. |
| `TEXT_ROLE_DISPLAY` 1 | The largest, for a few words. |
| `TEXT_ROLE_TITLE` 2 | A title. |
| `TEXT_ROLE_HEADING` 3 | A heading. |
| `TEXT_ROLE_BODY` 4 | Ordinary words. |
| `TEXT_ROLE_CAPTION` 5 | The smallest. |

### HorizontalAlign

Where words are from left to right.

| Value | What it means |
|---|---|
| `HORIZONTAL_ALIGN_UNSPECIFIED` 0 | As `HORIZONTAL_ALIGN_START`. |
| `HORIZONTAL_ALIGN_START` 1 | Where a line begins. |
| `HORIZONTAL_ALIGN_CENTER` 2 | In the middle. |
| `HORIZONTAL_ALIGN_END` 3 | Where a line ends. |

### VerticalAlign

Where words are from top to bottom.

| Value | What it means |
|---|---|
| `VERTICAL_ALIGN_UNSPECIFIED` 0 | As `VERTICAL_ALIGN_TOP`. |
| `VERTICAL_ALIGN_TOP` 1 | At the top. |
| `VERTICAL_ALIGN_MIDDLE` 2 | In the middle. |
| `VERTICAL_ALIGN_BOTTOM` 3 | At the bottom. |

### MediaFit

How a picture fills a place of another shape.

| Value | What it means |
|---|---|
| `MEDIA_FIT_UNSPECIFIED` 0 | As `MEDIA_FIT_COVER`, unless a field says otherwise. |
| `MEDIA_FIT_COVER` 1 | Fills the place. What sticks out is cut off. |
| `MEDIA_FIT_CONTAIN` 2 | Shows the whole picture, with room around it. |

### FocalPoint

The point of a picture that stays in view, in thousandths of its width and height.

| Field | What it is |
|---|---|
| `x` uint32 | From the left, 0 to 1000. |
| `y` uint32 | From the top, 0 to 1000. |

### Weekly

A time of the week.

| Field | What it is |
|---|---|
| `weekday` uint32 | 1 is Monday and 7 is Sunday. |
| `minute_of_day` uint32 | Minutes since midnight: 570 is 9:30. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "layout": {
    "name": "Harbor picnic",
    "visibility": "VISIBILITY_PUBLIC",
    "document": {
      "components": [
        {
          "id": "name",
          "name": "Name",
          "landscape": {
            "column": 3,
            "row": 4,
            "columns": 26,
            "rows": 5
          },
          "text": {
            "text": "Harbor picnic",
            "role": "TEXT_ROLE_DISPLAY",
            "color": "COLOR_TOKEN_ACCENT"
          }
        },
        {
          "id": "when",
          "name": "When and where",
          "landscape": {
            "column": 3,
            "row": 11,
            "columns": 26,
            "rows": 4
          },
          "text": {
            "text": "Saturday at noon, on the green",
            "role": "TEXT_ROLE_TITLE"
          }
        },
        {
          "id": "sign-up",
          "name": "Sign up",
          "landscape": {
            "column": 34,
            "row": 13,
            "columns": 10,
            "rows": 11
          },
          "qr": {
            "url": "https://harborlight.example/picnic",
            "label": "Sign up"
          }
        }
      ],
      "background": "COLOR_TOKEN_BACKGROUND"
    }
  }
}' \
  127.0.0.1:8490 \
  lumora.display.v1.ContentService/SaveLayout
```

Proto:

```
message SaveLayoutRequest { Layout layout = 1; }

message Layout {
  string id = 1;
  string name = 2;
  uint64 revision = 3; // goes up by one at each change
  Visibility visibility = 4;
  LayoutDocument document = 5;
  google.protobuf.Timestamp updated_at = 6;
}
```

Reply:

```
{
  "id": "0193f0b5-11d4-7a08-8c52-90d6b1e4f202",
  "name": "Harbor picnic",
  "revision": "1",
  "visibility": "VISIBILITY_PUBLIC",
  "document": {
    "components": [
      {
        "id": "name",
        "name": "Name",
        "landscape": {
          "column": 3,
          "row": 4,
          "columns": 26,
          "rows": 5
        },
        "text": {
          "text": "Harbor picnic",
          "role": "TEXT_ROLE_DISPLAY",
          "color": "COLOR_TOKEN_ACCENT"
        }
      },
      {
        "id": "when",
        "name": "When and where",
        "landscape": {
          "column": 3,
          "row": 11,
          "columns": 26,
          "rows": 4
        },
        "text": {
          "text": "Saturday at noon, on the green",
          "role": "TEXT_ROLE_TITLE"
        }
      },
      {
        "id": "sign-up",
        "name": "Sign up",
        "landscape": {
          "column": 34,
          "row": 13,
          "columns": 10,
          "rows": 11
        },
        "qr": {
          "url": "https://harborlight.example/picnic",
          "label": "Sign up"
        }
      }
    ],
    "background": "COLOR_TOKEN_BACKGROUND"
  },
  "updated_at": "2026-12-29T16:20:00Z"
}
```
