# PublishNotebook

Says what notebook the device has open: a whole summary each time, replacing the last. No summary means none is open. Needs the session’s stream open (`not-listening`).

`gRPC lumora.remote.v1.NotebookService/PublishNotebook`

Any role · One request, one reply

**Check that it is there.** Present offers this when `GetDesktopInfo` lists the capability `notebook-help`.

## Request

| Field | What it is |
|---|---|
| `notebook` NotebookSummary | The notebook. Absent means none is open. |

## Reply

| Field | What it is |
|---|---|
| `revision` uint64 | The revision of the summary the desktop holds for this device: the one sent, or a higher one that arrived first. 0 when it holds none. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### NotebookSummary

The open notebook, as the desktop’s producer sees it.

| Field | What it is |
|---|---|
| `notebook_id` string | The notebook: the device’s own id for it. |
| `title` string | Its title, for the producer. |
| `pages` list of NotebookPage | Its pages, in order. At most 500, each id once. |
| `current_page_id` string | The page the device is turned to. One of `pages`, or empty when the notebook has none. |
| `help_allowed` bool | The speaker’s switch: whether the producer may change this notebook. When false the desktop still shows the notebook but offers no controls; a request sent all the same is answered NOTEBOOK_OUTCOME_HELP_OFF. |
| `screen_locked` bool | Whether the speaker has locked the device’s screen against their own stray touches. Help still works; the desktop only shows it. |
| `on_screen` bool | Whether the room’s screen is showing the page now. |
| `revision` uint64 | Increases with every change to this summary. The desktop keeps the summary with the highest revision of a notebook, so that two publishes that pass each other on the way cannot leave it with the older. Never 0. |
| `asking_for_help` bool | Whether the speaker is asking the producer for help now. See “Asking for help” above for what ends it. |
| `asking_for_ms` uint64 | How long the speaker had been asking when the device sent this summary, in milliseconds: a length of time and not a time of day, because the device’s clock and the desktop’s may differ. The desktop counts on from there by its own clock, from the first summary that asks. 0 when `asking_for_help` is false. |

### NotebookPage

One page of the open notebook.

| Field | What it is |
|---|---|
| `page_id` string | The page: the device’s own id for it, stable while the notebook is open. |
| `revision` uint64 | Changes whenever the page’s picture would. Never 0. |
| `dark` bool | Whether the paper is dark (a blackboard), so that the desktop can frame the picture to suit. |
| `stroke_count` uint32 | How many strokes are on the page. |
| `aspect_ratio` float | Width over height, for drawing a placeholder. Greater than 0. |

Proto:

```
message PublishNotebookRequest {
  NotebookSummary notebook = 1;
}

message PublishNotebookResponse {
  uint64 revision = 1;
}
```
