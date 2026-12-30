# PlanService.GetRevision

Reads one revision, as it was published.

`gRPC lumora.plan.v1.PlanService/GetRevision`

Any role but viewer and publisher · One request, one reply

**What an operator sees.** Only what is published, as it was published. The draft is for those who plan.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `plan_id` string, required | The plan’s id. |
| `revision` int32 | 0: the last. |

## Reply

| Field | What it is |
|---|---|
| `revision` PlanRevision | Which revision it is. |
| `plan` PublishedPlan | What was published. |
| `people` list of ServingPerson | Empty for now: teams and volunteers aren’t built yet. |
| `changes` list of PlanChange | What changed since the revision before it, in the order of the run sheet. Empty for the first. |

## Errors

Every error has a gRPC code and a reason, whose domain is `lumora.plan.v1`. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or no such plan in it. An operator gets this for a plan that was never published. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### PlanRevision

A revision in a list.

| Field | What it is |
|---|---|
| `revision` int32 | From 1, one more each time. |
| `published_at` timestamp | When it was published. |
| `published_by` string | Their name now. “Former member” once they have left the church. |
| `sha256` string | SHA-256 of what was kept, in hex. For comparing, not for working out again. |

### PublishedPlan

A revision’s contents. It never changes, and names no people.

| Field | What it is |
|---|---|
| `plan_id` string | The plan’s id. |
| `revision` int32 | The revision. |
| `title` string | “Sunday Gathering”. |
| `day` string | “2027-01-10”. |
| `time_zone` string | An IANA name. |
| `campus_id` string | Empty: the whole church. |
| `campus_name` string | As it was called when the plan was published. |
| `times` list of PlanTime | Its times. |
| `items` list of PlanItem | The run sheet, in order. |
| `notes` string | The notes for the team. |

### ServingPerson

Somebody who has accepted. Not used yet.

| Field | What it is |
|---|---|
| `name` string | Their name. |
| `team_name` string | Their team. |
| `position_name` string | “Sound”, or “Camera 2”. |
| `time_ids` list of string | The times of the plan they are on. |
| `item_ids` list of string | The items they are named beside. One that is not in the revision is left out. |

### PlanChange

One difference between what is read and a revision before it. An item that differs in two ways is here twice.

| Field | What it is |
|---|---|
| `kind` PlanChangeKind | How it differs. |
| `item_id` string, one of these | The item it is about. With neither this nor `time_id`, it is about the plan itself. |
| `time_id` string, one of these | The time it is about. |
| `title` string | What it is called, now or when it was taken out. |
| `length_seconds_before` int32 | For a change of length: what it was. |
| `length_seconds_after` int32 | For a change of length: what it is. |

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

### PlanChangeKind

How something differs from the last revision.

| Value | What it means |
|---|---|
| `PLAN_CHANGE_KIND_UNSPECIFIED` 0 | Not set. |
| `PLAN_CHANGE_KIND_ADDED` 1 | It is new. |
| `PLAN_CHANGE_KIND_REMOVED` 2 | It was taken out. |
| `PLAN_CHANGE_KIND_MOVED` 3 | It is in another place among the items that are in both. |
| `PLAN_CHANGE_KIND_LENGTH` 4 | It is longer or shorter. |
| `PLAN_CHANGE_KIND_EDITED` 5 | Anything else in it: a title, a key, notes, when a time starts. |

### PlanTimeKind

What a time in a plan is.

| Value | What it means |
|---|---|
| `PLAN_TIME_KIND_UNSPECIFIED` 0 | Not set. |
| `PLAN_TIME_KIND_SERVICE` 1 | A service. All the services of a plan share its run sheet. |
| `PLAN_TIME_KIND_REHEARSAL` 2 | A rehearsal. |
| `PLAN_TIME_KIND_ARRIVAL` 3 | When the team arrives. |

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

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/plan/v1/plan.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "plan_id": "0199f3e0-0a10-7c2d-8b11-a1b2c3d4e501",
  "revision": 1
}' \
  watch.harborlight.example:443 \
  lumora.plan.v1.PlanService/GetRevision
```

Proto:

```
message GetPlanRevisionRequest {
  string church_id = 1;
  string plan_id = 2;
  int32 revision = 3;
}

message GetPlanRevisionResponse {
  PlanRevision revision = 1;
  PublishedPlan plan = 2;
  repeated ServingPerson people = 3;
  repeated PlanChange changes = 4;
}
```

Reply:

```
{
  "revision": {
    "revision": 1,
    "published_at": "2026-12-28T15:10:00Z",
    "published_by": "Amara Bello",
    "sha256": "5c0f1f0a7e4b1f7d2c9f6d4f0b7e1f7a90c1b6f3a2d8e4c5b6a7980f1e2d3c4b"
  },
  "plan": {
    "plan_id": "0199f3e0-0a10-7c2d-8b11-a1b2c3d4e501",
    "revision": 1,
    "title": "Sunday Gathering",
    "day": "2027-01-10",
    "time_zone": "America/New_York",
    "campus_id": "downtown",
    "campus_name": "Downtown",
    "times": [
      {
        "time_id": "0199f3e0-1b20-7c2d-8b11-a1b2c3d4e502",
        "kind": "PLAN_TIME_KIND_SERVICE",
        "starts": "09:00",
        "starts_at": "2027-01-10T14:00:00Z",
        "ends_at": "2027-01-10T14:07:30Z"
      }
    ],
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
    ]
  }
}
```
