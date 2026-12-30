# PlanService.Publish

Makes the draft the plan’s next revision, for operators to read.

`gRPC lumora.plan.v1.PlanService/Publish`

Producer, media manager, administrator or owner · One request, one reply

**A revision never changes.** Change the plan after this and you change the draft. Whoever reads the published plan sees that when you publish again. Nobody is written to.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `plan_id` string, required | The plan’s id. |
| `expected_version` string, required | The `version` of the draft you mean to publish. |

## Reply

| Field | What it is |
|---|---|
| `plan` Plan | The plan, as it is now. |
| `revision` PlanRevision | What was published. |

## Errors

Every error has a gRPC code and a reason, whose domain is `lumora.plan.v1`. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it, or only for other campuses. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or no such plan in it. An operator gets this for a plan that was never published. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `VERSION_MOVED` ABORTED | Someone changed the plan since you read it. Read it again. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `ARCHIVED` FAILED_PRECONDITION | The plan was put away. Restore it first. |
| `TEMPLATE` FAILED_PRECONDITION | A template isn’t published. Copy it to a day. |
| `NOTHING_CHANGED` FAILED_PRECONDITION | Nothing has changed since it was last published. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Plan

A plan or a template, as it is drafted.

| Field | What it is |
|---|---|
| `plan_id` string | The plan’s id. |
| `is_template` bool | Whether it is a template. |
| `details` PlanDetails | What the church says of it. |
| `time_zone` string | An IANA name: the campus’s, or the church’s. Kept from when it was made. |
| `items` list of PlanItem | In order. At most 300. |
| `version` string | Send it as `expected_version` with a change. It covers the details and the run sheet. Publishing doesn’t move it. |
| `published_revision` int32 | The last revision. 0: never published. |
| `published_at` timestamp | When that was published. |
| `counts` PlanCounts | All zero for now: plans have no people yet. |
| `present_copies` list of PresentCopy | Empty for now: Lumora Present can’t fetch plans yet. |
| `archived_at` timestamp | When it was put away. Not set for one that wasn’t. |
| `created_at` timestamp | When it was made. |
| `updated_at` timestamp | When it was last changed. |

### PlanRevision

A revision in a list.

| Field | What it is |
|---|---|
| `revision` int32 | From 1, one more each time. |
| `published_at` timestamp | When it was published. |
| `published_by` string | Their name now. “Former member” once they have left the church. |
| `sha256` string | SHA-256 of what was kept, in hex. For comparing, not for working out again. |

### PlanDetails

What planners decide about a plan, apart from its run sheet.

| Field | What it is |
|---|---|
| `title` string | “Sunday Gathering”. 1 to 120 characters, one line. |
| `day` string | “2027-01-10”: from a year ago to two years ahead. Empty in a template. |
| `campus_id` string | Empty: the whole church. It is set when the plan is made, and does not change after. |
| `times` list of PlanTime | At most 20, with at least one service, unless it is a template. |
| `needs` list of PositionNeed | Leave it empty. Positions aren’t built yet, and a request that names one is refused. |
| `notes` string | For the team. At most 4,000 characters. |
| `live_event_id` string | The service it goes out as, if there is one. The plan links to it and changes nothing about it. |

### PlanItem

One line of a run sheet. When it starts is not sent: it is the service’s start and the lengths before it.

| Field | What it is |
|---|---|
| `item_id` string | A UUID that you make. It stays through every change and revision. |
| `kind` PlanItemKind | What it is. |
| `title` string | 1 to 160 characters, one line. |
| `length_seconds` int32 | From 0, not planned, to 86,400. |
| `notes` string | For the team, never for the screen. At most 2,000 characters. |
| `song` SongDetails | Only for a song. |
| `reference` string | “Psalm 121”, only for a reading. At most 200 characters. |

### PlanCounts

How far a plan’s people are. All zero for now: plans have no people yet.

| Field | What it is |
|---|---|
| `needed` int32 | How many places it has. |
| `accepted` int32 | Those who said yes. |
| `waiting` int32 | Asked, with no answer yet. |
| `not_asked` int32 | Somebody is chosen, and not asked. |
| `open` int32 | Nobody is in it, or not for every service. |

### PresentCopy

A revision that a Lumora Present says it has. Not used yet.

| Field | What it is |
|---|---|
| `key_name` string | The plan key’s name: “Booth Mac”. |
| `revision` int32 | The revision. |
| `reported_at` timestamp | When it said so. |

### PlanTime

One of a plan’s times: “Service, 9:00 AM”. The plan’s services share its run sheet.

| Field | What it is |
|---|---|
| `time_id` string | A UUID that you make. Unique in the plan. It stays when the time is changed. |
| `kind` PlanTimeKind | What it is. |
| `name` string | Its own name, “Sound check”. At most 60 characters; empty for the kind’s. |
| `day_offset` int32 | The day, counted from the plan’s: 0 is the day itself, -3 a Thursday rehearsal for a Sunday. From -30 to 30; services from 0 to 7. |
| `starts` string | “09:00”. |
| `length_minutes` int32 | From 0 to 1,440. For a service, 0 is as long as its run sheet. |
| `team_ids` list of string | Leave it empty. Teams aren’t built yet, and a request that names one is refused. |
| `starts_at` timestamp | When it starts, as an instant. In answers only, and not in a template. |
| `ends_at` timestamp | When it ends, likewise. |

### PositionNeed

How many people a plan needs in a position. Not used yet.

| Field | What it is |
|---|---|
| `position_id` string | The position’s id. |
| `count` int32 | From 1 to 50. The places are numbered from 1: with two for Camera, the second is “Camera 2”. |

### PlanItemKind

What an item of a run sheet is.

| Value | What it means |
|---|---|
| `PLAN_ITEM_KIND_UNSPECIFIED` 0 | Not set: ordinary. |
| `PLAN_ITEM_KIND_OTHER` 1 | Anything without a kind of its own: a welcome, a prayer, communion. |
| `PLAN_ITEM_KIND_HEADING` 2 | Names the part of the service that follows: “Response”. It has no length. |
| `PLAN_ITEM_KIND_SONG` 3 | A song. |
| `PLAN_ITEM_KIND_READING` 4 | A reading. |
| `PLAN_ITEM_KIND_MESSAGE` 5 | The message. |
| `PLAN_ITEM_KIND_MEDIA` 6 | A video, or other media. |

### SongDetails

Which song it is. Never the words or the chords.

| Field | What it is |
|---|---|
| `authors` list of string | At most 10, of 120 characters each. |
| `ccli_song_number` string | At most 32 characters; may be empty. |
| `key` string | “D”, “E flat”. At most 32 characters; may be empty. |
| `arrangement` string | “Acoustic”. At most 80 characters; may be empty. |

### PlanTimeKind

What a time in a plan is.

| Value | What it means |
|---|---|
| `PLAN_TIME_KIND_UNSPECIFIED` 0 | Not set. |
| `PLAN_TIME_KIND_SERVICE` 1 | A service. All the services of a plan share its run sheet. |
| `PLAN_TIME_KIND_REHEARSAL` 2 | A rehearsal. |
| `PLAN_TIME_KIND_ARRIVAL` 3 | When the team arrives. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/plan/v1/plan.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c432a",
  "church_id": "harbor-light",
  "plan_id": "0199f3e0-0a10-7c2d-8b11-a1b2c3d4e501",
  "expected_version": "2"
}' \
  watch.harborlight.example:443 \
  lumora.plan.v1.PlanService/Publish
```

Proto:

```
message PublishPlanRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string plan_id = 3;
  string expected_version = 4;
}

message PublishPlanResponse {
  Plan plan = 1;
  PlanRevision revision = 2;
}
```

Reply:

```
{
  "plan": {
    "plan_id": "0199f3e0-0a10-7c2d-8b11-a1b2c3d4e501",
    "details": {
      "title": "Sunday Gathering",
      "day": "2027-01-10",
      "campus_id": "downtown",
      "times": [
        {
          "time_id": "0199f3e0-1b20-7c2d-8b11-a1b2c3d4e502",
          "kind": "PLAN_TIME_KIND_SERVICE",
          "starts": "09:00",
          "starts_at": "2027-01-10T14:00:00Z",
          "ends_at": "2027-01-10T14:07:30Z"
        }
      ]
    },
    "time_zone": "America/New_York",
    "version": "2",
    "created_at": "2026-12-28T15:02:10Z",
    "updated_at": "2026-12-28T15:04:41Z",
    "items": [
      {
        "item_id": "0199f3e0-2c30-7c2d-8b11-a1b2c3d4e503",
        "kind": "PLAN_ITEM_KIND_OTHER",
        "title": "Welcome",
        "length_seconds": 180
      },
      {
        "item_id": "0199f3e0-3d40-7c2d-8b11-a1b2c3d4e504",
        "kind": "PLAN_ITEM_KIND_SONG",
        "title": "Holy, Holy, Holy",
        "length_seconds": 270,
        "song": {
          "authors": [
            "Reginald Heber",
            "John B. Dykes"
          ],
          "key": "D"
        }
      }
    ],
    "published_revision": 1,
    "published_at": "2026-12-28T15:10:00Z"
  },
  "revision": {
    "revision": 1,
    "published_at": "2026-12-28T15:10:00Z",
    "published_by": "Amara Bello",
    "sha256": "5c0f1f0a7e4b1f7d2c9f6d4f0b7e1f7a90c1b6f3a2d8e4c5b6a7980f1e2d3c4b"
  }
}
```
