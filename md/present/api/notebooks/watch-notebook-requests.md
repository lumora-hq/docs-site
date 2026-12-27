# WatchNotebookRequests

Opens the stream the desktop’s requests arrive on. While it is open the device can be helped; when it ends the desktop forgets the device’s notebook. The first message carries no request. The stream ends with `no-session` or `remote-disabled` when the session does, and with ABORTED `replaced` when the device opens another.

`gRPC lumora.remote.v1.NotebookService/WatchNotebookRequests`

Any role · One request, a stream of replies

**Check that it is there.** Present offers this when `GetDesktopInfo` lists the capability `notebook-help`.

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `sent_ms` uint64 | Milliseconds since the desktop opened this stream, when it sent this message. 0 or close to it in the first message. |
| `request` NotebookRequest | The request. Absent in the first message and in the messages that only show the stream is alive. |
| `shows_asking_for_help` bool | In the first message: whether this desktop makes its producer notice a speaker who asks for help (NotebookSummary.asking_for_help). False from a desktop released before that; then nobody would be told. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### NotebookRequest

One change the producer asks for.

| Field | What it is |
|---|---|
| `request_id` string | Identifies the request in [AnswerNotebookRequest](/present/api/notebooks/answer-notebook-request): a UUID made by the desktop. |
| `notebook_id` string | The notebook the producer was looking at. A device with another notebook open, or none, answers NOTEBOOK_OUTCOME_NOTHING_OPEN. |
| `valid_ms` uint32 | How long the request is good for, in milliseconds, counted from when the desktop sent it. A device that receives it later than that drops it (see WatchNotebookRequestsResponse). The desktop waits a second or so longer for the answer, so that an answer made in time has time to arrive. 0 means the desktop gave no limit. It is longer for AddPicturePage, which takes longer on the way: read it from the request. |
| `add_page` AddPage, one of these | Add a page. |
| `move_page` MovePage, one of these | Move a page. |
| `delete_page` DeletePage, one of these | Delete a page. |
| `show_page` ShowPage, one of these | Turn to a page. |
| `remove_last_stroke` RemoveLastStroke, one of these | Remove the last stroke of a page. |
| `erase_near` EraseNear, one of these | Erase near a point of a page. |
| `clear_page` ClearPage, one of these | Clear a page. |
| `undo_last_change` UndoLastChange, one of these | Take back the last change made this way. |
| `add_picture_page` AddPicturePage, one of these | Add a page that is a picture. |
| `acknowledge_help` AcknowledgeHelp, one of these | Tell the speaker the producer has seen that they are asking for help. |

### AddPage

AddPage adds a blank page, like the page before it.

| Field | What it is |
|---|---|
| `after_page_id` string | The page it goes after. Empty means at the end. |
| `show` bool | Whether the device turns to the new page. |

### MovePage

MovePage moves a page.

| Field | What it is |
|---|---|
| `page_id` string | The page. |
| `to_index` uint32 | Its index afterwards, from 0. An index past the end means the end. |

### DeletePage

DeletePage removes a page.

| Field | What it is |
|---|---|
| `page_id` string | The page. |

### ShowPage

ShowPage turns the device to a page.

| Field | What it is |
|---|---|
| `page_id` string | The page. |

### RemoveLastStroke

RemoveLastStroke takes away the stroke drawn last on a page.

| Field | What it is |
|---|---|
| `page_id` string | The page. |

### EraseNear

EraseNear takes away the strokes that pass near a point of a page: where the producer clicked on its picture.

| Field | What it is |
|---|---|
| `page_id` string | The page. |
| `x` float | The point, from the page’s top left corner: `x` as a fraction of the page’s width, `y` of its height, each from 0 to 1. |
| `y` float | How far down the page, as a fraction of its height, from 0 to 1. |
| `radius` float | How near, as a fraction of the page’s width. Greater than 0, at most 1. |

### ClearPage

ClearPage takes away all of a page’s ink.

| Field | What it is |
|---|---|
| `page_id` string | The page. |

### UndoLastChange

UndoLastChange takes back the last change made through this service, if it still can be.

### AddPicturePage

AddPicturePage adds a page whose whole face is a picture the producer chose: a map, a photograph, a page of notes. The whole picture shows. The device chooses the shape of the page around it, and the speaker writes on it as on any other page. A device that cannot read the picture answers NOTEBOOK_OUTCOME_UNSUPPORTED.

| Field | What it is |
|---|---|
| `after_page_id` string | The page it goes after. Empty means at the end. |
| `show` bool | Whether the device turns to the new page. |
| `format` ImageFormat | Encoding. JPEG or PNG; unspecified is treated as JPEG. |
| `data` bytes | The encoded picture, upright (no orientation to apply). At most 1.5 MiB (1,572,864 bytes). The desktop checks its size and how it begins. |
| `width` uint32 | Its size in pixels. Each from 1 to 1920. |
| `height` uint32 | Its height in pixels, from 1 to 1920. |

### AcknowledgeHelp

The producer’s answer to a speaker who is asking for help: “I’m on it”. It changes nothing in the notebook, so the device answers it whatever `notebook_id` says and with `help_allowed` off: DONE, or NOTHING_TO_DO when the speaker is not asking any more. The device then publishes a summary that does not ask.

### ImageFormat

The encoding of a picture.

| Value | What it means |
|---|---|
| `IMAGE_FORMAT_UNSPECIFIED` 0 | Not set; treated as JPEG. |
| `IMAGE_FORMAT_JPEG` 1 | JPEG. |
| `IMAGE_FORMAT_PNG` 2 | PNG. |

Proto:

```
message WatchNotebookRequestsRequest {}

message WatchNotebookRequestsResponse {
  uint64 sent_ms = 1;
  NotebookRequest request = 2;
  bool shows_asking_for_help = 3;
}
```
