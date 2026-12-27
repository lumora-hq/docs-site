# PublishLayout

Sends screens what is saved now: their groups’ playlists and schedules, and all that these use, as one revision that never changes.

`gRPC lumora.display.v1.DisplayService/PublishLayout`

Editor or higher · One request, one reply

**A refusal comes as an answer.** When something stops it, the call still succeeds, `publication` is absent, and `issues` says what to put right.

## Request

| Field | What it is |
|---|---|
| `request_id` string, required | A UUID that you make up for this one. Sending the same one again gives the first answer and publishes nothing twice, so it is safe to retry. Only a check doesn’t need it. |
| `group_ids` list of string, required | The groups to publish to. |
| `activate_at` timestamp | When the screens change, all together. Absent or past: each as soon as it has everything. |
| `note` string | For whoever looks back at this later, at most 500 characters. |
| `validate_only` bool | Only says what is wrong, and publishes nothing. |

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
| `INVALID_ARGUMENT`  | `request_id` isn’t a UUID, no group is named, or the note is too long. |
| `NOT_FOUND`  | One of the groups isn’t here. |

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
  -import-path proto -proto lumora/display/v1/display.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "request_id": "0f2f9d5c-7a34-4f0c-8c1b-5b8f2f6e1a90",
  "group_ids": [
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
    "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
  ],
  "activate_at": "2027-01-02T12:00:00Z",
  "note": "The picnic"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.DisplayService/PublishLayout
```

Proto:

```
message PublishRequest {
  string request_id = 1; // a UUID; the same one again returns the first answer
  repeated string group_ids = 2;
  google.protobuf.Timestamp activate_at = 3; // absent: as soon as staged
  string note = 4;
  bool validate_only = 5;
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
    "revision": "01943c9e-04b1-7a55-8f20-c7d913e86a71",
    "group_ids": [
      "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
      "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
    ],
    "note": "The picnic",
    "created_by": "Ruth Adeyemi",
    "created_at": "2026-12-30T15:00:00Z",
    "activate_at": "2027-01-02T12:00:00Z",
    "state": "ROLLOUT_STATE_ROLLING_OUT",
    "targets": 5
  },
  "issues": [
    {
      "severity": "ISSUE_SEVERITY_WARNING",
      "code": "nothing_to_show",
      "message": "\"Hallways\" has no playlist and no schedule, so its screens show the built-in welcome.",
      "group_id": "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
    }
  ]
}
```
