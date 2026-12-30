# PlanAccessService.Get

Says what the token’s person may do with plans. It works for every member.

`gRPC lumora.plan.v1.PlanAccessService/Get`

Any member · One request, one reply

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |

## Reply

| Field | What it is |
|---|---|
| `may_plan` bool | They may make and change plans, now that they have passed a second step. |
| `only_campus_ids` list of string | They plan for these campuses alone. Empty, with `may_plan`: for all, and for the whole church. |
| `leads_team_ids` list of string | Empty for now: teams and volunteers aren’t built yet. |
| `may_read_published` bool | They read published plans, and no drafts. |
| `may_administer` bool | They are an owner or administrator for the whole church. Nothing in Plan needs that yet. |
| `volunteer_ids` list of string | Empty for now: teams and volunteers aren’t built yet. |
| `second_step_waiting` bool | Something above waits for a second step with this session. |
| `mail_problem` string | Why this server can’t send email, for a person. Empty when it can. Plans work without it. |

## Errors

Every error has a gRPC code and a reason, whose domain is `lumora.plan.v1`. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/plan/v1/plan.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light"
}' \
  watch.harborlight.example:443 \
  lumora.plan.v1.PlanAccessService/Get
```

Proto:

```
message GetPlanAccessRequest {
  string church_id = 1;
}

message GetPlanAccessResponse {
  bool may_plan = 1;
  repeated string only_campus_ids = 2;
  repeated string leads_team_ids = 3;
  bool may_read_published = 4;
  bool may_administer = 5;
  repeated string volunteer_ids = 6;
  bool second_step_waiting = 7;
  string mail_problem = 8;
}
```

Reply:

```
{
  "may_plan": true
}
```
