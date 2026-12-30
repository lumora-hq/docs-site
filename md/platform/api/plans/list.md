# PlanService.List

Lists plans: those to come, those that are over, the templates, or what was put away.

`gRPC lumora.plan.v1.PlanService/List`

Any role but viewer and publisher · One request, one reply

**What an operator sees.** Only what is published, as it was published. The draft is for those who plan.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `filter` PlanFilter | Which plans. |
| `campus_id` string | Only this campus’s. Empty: all, and the whole church’s. |
| `page_size` int32 | At most 100; 50 when 0. |
| `page_token` string | `next_page_token` of the page before, asked for with the same filters and order; empty for the first. |
| `query` string | Part of the title, in any case: at most 100 characters, on one line. No character stands for others. Empty: whatever the title. |
| `published` bool, one of these | Those that were published at least once, or those that never were. An operator has only the former in any case. |
| `order` PlanOrder | The order. Not set: the one that goes with `filter`. |
| `page` int32 | Which page, counted from 1, in place of `page_token`: the last one, if there are fewer. The answer then says how many there are. When plans come or go between two pages, one may be on both or on neither. 0: by `page_token`. |

## Reply

| Field | What it is |
|---|---|
| `plans` list of PlanSummary | The plans. |
| `next_page_token` string | Empty when there are no more. |
| `coming_up` PlanCounts | All zero for now: plans have no people yet. |
| `total` int32, one of these | How many there are of what is asked for, on every page. Set only when the request names a `page`. |
| `page` int32 | Which page this is. 0 when the request named none. |

## Errors

Every error has a gRPC code and a reason, whose domain is `lumora.plan.v1`. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### PlanFilter

Which plans a list is of.

| Value | What it means |
|---|---|
| `PLAN_FILTER_UNSPECIFIED` 0 | Not set: those to come. |
| `PLAN_FILTER_COMING_UP` 1 | Today and after, nearest first. |
| `PLAN_FILTER_PAST` 2 | Before today, latest first. |
| `PLAN_FILTER_TEMPLATES` 3 | By title. |
| `PLAN_FILTER_ARCHIVED` 4 | What was put away, latest first. Planners only. |

### PlanOrder

The order of a list of plans.

| Value | What it means |
|---|---|
| `PLAN_ORDER_UNSPECIFIED` 0 | Not set: the order that goes with the filter. |
| `PLAN_ORDER_EARLIEST` 1 | The first day first. What has no day, a template, is after the rest. |
| `PLAN_ORDER_LATEST` 2 | The last day first. What has no day is before the rest. |
| `PLAN_ORDER_TITLE` 3 | By title. |

### PlanSummary

A plan in a list.

| Field | What it is |
|---|---|
| `plan_id` string | The plan’s id. |
| `is_template` bool | Whether it is a template. |
| `title` string | Its title. |
| `day` string | Its day. Empty for a template. |
| `campus_id` string | Its campus. Empty: the whole church. |
| `time_zone` string | The time zone its times are in. |
| `times` list of PlanTime | Its times. |
| `counts` PlanCounts | All zero for now: plans have no people yet. |
| `published_revision` int32 | 0: never published. |
| `changed_since` bool | The draft differs from it. Never set for an operator. |
| `item_count` int32 | How many items its run sheet has. |

### PlanCounts

How far a plan’s people are. All zero for now: plans have no people yet.

| Field | What it is |
|---|---|
| `needed` int32 | How many places it has. |
| `accepted` int32 | Those who said yes. |
| `waiting` int32 | Asked, with no answer yet. |
| `not_asked` int32 | Somebody is chosen, and not asked. |
| `open` int32 | Nobody is in it, or not for every service. |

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
  "church_id": "harbor-light",
  "filter": "PLAN_FILTER_COMING_UP"
}' \
  watch.harborlight.example:443 \
  lumora.plan.v1.PlanService/List
```

Proto:

```
message ListPlansRequest {
  string church_id = 1;
  PlanFilter filter = 2;
  string campus_id = 3;
  int32 page_size = 4;
  string page_token = 5;
  string query = 6;
  optional bool published = 7;
  PlanOrder order = 8;
  int32 page = 9;
}

message ListPlansResponse {
  repeated PlanSummary plans = 1;
  string next_page_token = 2;
  PlanCounts coming_up = 3;
  optional int32 total = 4;
  int32 page = 5;
}
```

Reply:

```
{
  "plans": [
    {
      "plan_id": "0199f3e0-0a10-7c2d-8b11-a1b2c3d4e501",
      "title": "Sunday Gathering",
      "day": "2027-01-10",
      "campus_id": "downtown",
      "time_zone": "America/New_York",
      "times": [
        {
          "time_id": "0199f3e0-1b20-7c2d-8b11-a1b2c3d4e502",
          "kind": "PLAN_TIME_KIND_SERVICE",
          "starts": "09:00",
          "starts_at": "2027-01-10T14:00:00Z",
          "ends_at": "2027-01-10T14:07:30Z"
        }
      ],
      "published_revision": 1,
      "item_count": 2
    }
  ]
}
```
