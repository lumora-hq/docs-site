# RollBack

Publishes an earlier revision’s content again, as a new revision, at once.

`gRPC lumora.display.v1.SchedulingService/RollBack`

Editor or higher · One request, one reply

## Request

| Field | What it is |
|---|---|
| `request_id` string, required | A UUID that you make up for this one. Sending the same one again gives the first answer and does nothing twice, so it is safe to retry. |
| `revision` string, required | The revision to bring back. |

## Reply

| Field | What it is |
|---|---|
| `publication` Publication | What was published. Absent when nothing was. |
| `issues` list of PublishIssue | What was found: errors, which stop it, and warnings, which don’t. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | `request_id` isn’t a UUID. |
| `FAILED_PRECONDITION`  | All the groups it went to have been deleted. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

## Types

### Publication

What was published once, and how far it has come.

| Field | What it is |
|---|---|
| `revision` string | Its id. |
| `group_ids` list of string | The groups it went to. |
| `note` string | What the person wrote. |
| `created_by` string | Who published it. |
| `created_at` timestamp | When it was published. |
| `activate_at` timestamp | When the screens change. Absent: as soon as each is ready. |
| `rollback_of` string | The revision whose content it brought back. Empty: none. |
| `state` RolloutState | How far the screens are, all together. |
| `targets` uint32 | How many screens should show it. |
| `staged` uint32 | How many have everything and wait for the time. |
| `active` uint32 | How many say that they show it. |
| `failed` uint32 | How many could not get it ready. They go on with what they had. |

### PublishIssue

Something that was found while checking.

| Field | What it is |
|---|---|
| `severity` IssueSeverity | Whether it stops the publishing. |
| `code` string | What it is, for your code. [Make and publish](/display/publish#what-the-checks-say) lists them all. |
| `message` string | The same in words for people. |
| `subject_id` string | The id of the layout, playlist, schedule or picture it is about. |
| `group_id` string | The group it is about. |

### RolloutState

How far the screens are with a revision.

| Value | What it means |
|---|---|
| `ROLLOUT_STATE_UNSPECIFIED` 0 | Never used. |
| `ROLLOUT_STATE_ROLLING_OUT` 1 | Some screens have not said yet that they show it. |
| `ROLLOUT_STATE_PARTIAL` 2 | Some show it, and at least one failed. |
| `ROLLOUT_STATE_COMPLETE` 3 | Every screen has said that it shows it, or there was none to wait for. |
| `ROLLOUT_STATE_FAILED` 4 | None shows it, and at least one failed. |
| `ROLLOUT_STATE_SUPERSEDED` 5 | A later revision took its place first. |

### IssueSeverity

Whether a finding stops the publishing.

| Value | What it means |
|---|---|
| `ISSUE_SEVERITY_UNSPECIFIED` 0 | Never used. |
| `ISSUE_SEVERITY_WARNING` 1 | Worth a look. It is published all the same. |
| `ISSUE_SEVERITY_ERROR` 2 | Nothing is published until it is put right. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "request_id": "b8f0a1c2-6a5d-4e0b-9f43-1d7c92e5a604",
  "revision": "01943710-8c2d-7e19-a3b4-52f0e6d17c61"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/RollBack
```

Proto:

```
message RollBackRequest {
  string request_id = 1;
  string revision = 2;
}

message PublishResponse {
  Publication publication = 1; // absent when nothing was published
  repeated PublishIssue issues = 2;
}
```

Reply:

```
{
  "publication": {
    "revision": "01943d02-5b9e-7f61-84d3-9a6c1e07b2f1",
    "group_ids": [
      "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01"
    ],
    "created_by": "Sam Ortega",
    "created_at": "2027-01-03T20:00:00Z",
    "rollback_of": "01943710-8c2d-7e19-a3b4-52f0e6d17c61",
    "state": "ROLLOUT_STATE_ROLLING_OUT",
    "targets": 3
  }
}
```
