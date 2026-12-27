# AddItem

Adds a song, a reading or a heading.

`gRPC lumora.remote.v1.ServicePlanService/AddItem`

Producer or higher · One request, one reply

## Request

| Field | What it is |
|---|---|
| `edit` PlanEdit | Identity and plan. |
| `index` uint32, one of these | Where it goes: its index afterwards. Absent means the end. |
| `song_id` string, one of these | A song by id. |
| `scripture_reference` string, one of these | A reading, as typed: “John 3:16-18”. |
| `heading` string, one of these | A heading’s title. |

## Reply

| Field | What it is |
|---|---|
| `command_id` string | The command’s id. |
| `duplicate` bool | Whether it had been seen before. |
| `plan` Plan | The plan as it is now. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Turn the controls off, open a new session and follow the status again. Do not send the command again. |
| `not-permitted` PERMISSION_DENIED | The device’s role is too low. This needs Producer or higher. |
| `stale-instance` FAILED_PRECONDITION | Present was started again. Read the status, and let the person choose again. |
| `invalid-command-id` INVALID_ARGUMENT | `command_id` is missing or isn’t a UUID. |
| `rate-limited` RESOURCE_EXHAUSTED | Too many commands. One session may send 30 at once, then 20 a second. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### PlanEdit

Identifies an edit.

| Field | What it is |
|---|---|
| `command.command_id` string, required | Client-generated UUID. |
| `command.instance_id` string, required | `instance_id` of the status the client was showing when the person acted. Required: a command against another run is refused with `stale-instance`. |
| `command.confirmed` bool | Set when the person confirmed an action listed in `Session.confirmation_required`. |
| `plan_id` string | The plan. |
| `expected_revision` uint64 | If not 0, the edit is made only while the plan is at this revision. |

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

let (outcome, plan) = await controller.edit(
  .addSong(songID: song.id, index: nil),
  planID: plan.id,
  expectedRevision: plan.revision,
  shownInstance: update.instanceID,
  confirmed: false
)
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

// The client adds the command id and the run.
val outcome = controller.addPlanItem(
    plan.id, plan.revision, NewPlanItem.SongItem(hit.id)
)
```

Proto:

```
message AddItemRequest {
  PlanEdit edit = 1;
  optional uint32 index = 2;
  oneof content {
    string song_id = 10;
    string scripture_reference = 11;
    string heading = 12;
  }
}

message PlanEditReply {
  string command_id = 1;
  bool duplicate = 2;
  Plan plan = 3;
}
```
