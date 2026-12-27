# ListPlans

Lists upcoming plans, soonest first.

`gRPC lumora.remote.v1.ServicePlanService/ListPlans`

Any role · One request, one reply

## Request

| Field | What it is |
|---|---|
| `page_size` uint32 | Most entries. |
| `page_token` string | Token from the previous page. |

## Reply

| Field | What it is |
|---|---|
| `plans` list of PlanSummary | Plans. |
| `next_page_token` string | Token for the next page; empty when there is none. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `no-session` UNAUTHENTICATED | The token has ended, or belongs to another connection. Open a new session. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |
| `desktop-unavailable` UNAVAILABLE | Present’s core isn’t answering. The status stream says when it is back. |

## Types

### PlanSummary

A plan in a list.

| Field | What it is |
|---|---|
| `plan_id` string | The plan. |
| `title` string | Title. |
| `scheduled_start` timestamp | When it starts; absent when unscheduled. |
| `item_count` uint32 | Items, headings not counted. |
| `presented` bool | Whether it is the plan loaded to present. |

Swift:

```
import LumoraRemoteClient

let content = ContentService(controller: controller)
let plans = try await content.plans()
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

val plans = controller.plans()
```

Proto:

```
message ListPlansRequest {
  uint32 page_size = 1;
  string page_token = 2;
}

message ListPlansResponse {
  repeated PlanSummary plans = 1;
  string next_page_token = 2;
}
```
