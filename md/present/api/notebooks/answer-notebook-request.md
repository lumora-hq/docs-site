# AnswerNotebookRequest

Gives the outcome of one request.

`gRPC lumora.remote.v1.NotebookService/AnswerNotebookRequest`

Any role · One request, one reply

**Check that it is there.** Present offers this when `GetDesktopInfo` lists the capability `notebook-help`.

## Request

| Field | What it is |
|---|---|
| `request_id` string | The request. |
| `outcome` NotebookOutcome | What became of it. |

## Reply

It has no fields.

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### NotebookOutcome

What became of a request.

| Value | What it means |
|---|---|
| `NOTEBOOK_OUTCOME_UNSPECIFIED` 0 | Not set. The desktop reads it as NOTEBOOK_OUTCOME_UNSUPPORTED. |
| `NOTEBOOK_OUTCOME_DONE` 1 | The device made the change. |
| `NOTEBOOK_OUTCOME_HELP_OFF` 2 | The speaker has switched the producer’s help off. |
| `NOTEBOOK_OUTCOME_NOTHING_OPEN` 3 | No notebook is open, or not the one the request names. |
| `NOTEBOOK_OUTCOME_PAGE_GONE` 4 | The page is no longer in the notebook. |
| `NOTEBOOK_OUTCOME_NOTHING_TO_DO` 5 | There was nothing to change: no ink to take away, the page already there, nothing to undo, nobody asking for help. |
| `NOTEBOOK_OUTCOME_UNSUPPORTED` 6 | This version of the device’s app does not know the change, or cannot read the picture it carries. |

Proto:

```
message AnswerNotebookRequestRequest {
  string request_id = 1;
  NotebookOutcome outcome = 2;
}

message AnswerNotebookRequestResponse {}
```
