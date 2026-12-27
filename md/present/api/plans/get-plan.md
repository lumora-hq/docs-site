# GetPlan

Returns one plan.

`gRPC lumora.remote.v1.ServicePlanService/GetPlan`

Any role · One request, one reply

## Request

| Field | What it is |
|---|---|
| `plan_id` string | The plan. |

## Reply

| Field | What it is |
|---|---|
| `plan` Plan | The plan. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `not-found` NOT_FOUND | There is no such thing here. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### Plan

A whole plan.

| Field | What it is |
|---|---|
| `plan_id` string | The plan. |
| `revision` uint64 | Revision; send it back as `expected_revision` when editing. |
| `title` string | Title. |
| `scheduled_start` timestamp | When it starts. |
| `items` list of PlanItem | Items in order. |
| `presented` bool | Whether it is the plan loaded to present. |

### PlanItem

One entry of a plan.

| Field | What it is |
|---|---|
| `item_id` string | The item. |
| `title` string | Title. |
| `kind` string | “song”, “scripture”, “presentation”, “media”, “heading”, or another word a newer desktop may add. |
| `detail` string | A second line: a song’s key, a reading’s translation. |
| `duration_seconds` uint32 | Planned length in seconds; 0 when not planned. |
| `notes` string | Notes for the team. |
| `broken` bool | Whether what it shows no longer exists. |
| `slide_count` uint32 | Number of slides. |
| `first_slide_content_hash` string | The first slide’s picture key, for a thumbnail; empty when none. |
| `song_id` string | The song it shows, for [GetSong](/present/api/library/get-song); empty when it is not a song. |
| `scripture_reference` string | For a reading: the passage written out as the desktop shows it, for example “John 3:16-18”, for [GetPassage](/present/api/library/get-passage). Empty otherwise. |
| `translation` string | For a reading: the translation’s abbreviation, for example “KJV”. Empty otherwise. |

Swift:

```
import LumoraRemoteClient

let content = ContentService(controller: controller)
let plan = try await content.plan(id: summary.id)
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

val plan = controller.plan(summary.id)
```

Proto:

```
message GetPlanRequest {
  string plan_id = 1;
}

message GetPlanResponse {
  Plan plan = 1;
}
```
