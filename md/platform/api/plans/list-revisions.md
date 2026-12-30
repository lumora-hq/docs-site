# PlanService.ListRevisions

Lists what was published of a plan, newest first.

`gRPC lumora.plan.v1.PlanService/ListRevisions`

Any role but viewer and publisher · One request, one reply

**What an operator sees.** Only what is published, as it was published. The draft is for those who plan.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `plan_id` string, required | The plan’s id. |
| `page_size` int32 | At most 100; 50 when 0. |
| `page_token` string | The `next_page_token` of the page before. Empty for the first. |

## Reply

| Field | What it is |
|---|---|
| `revisions` list of PlanRevision | The revisions, newest first. |
| `next_page_token` string | Empty when there are no more. |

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

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/plan/v1/plan.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "plan_id": "0199f3e0-0a10-7c2d-8b11-a1b2c3d4e501"
}' \
  watch.harborlight.example:443 \
  lumora.plan.v1.PlanService/ListRevisions
```

Proto:

```
message ListPlanRevisionsRequest {
  string church_id = 1;
  string plan_id = 2;
  int32 page_size = 3;
  string page_token = 4;
}

message ListPlanRevisionsResponse {
  repeated PlanRevision revisions = 1;
  string next_page_token = 2;
}
```

Reply:

```
{
  "revisions": [
    {
      "revision": 1,
      "published_at": "2026-12-28T15:10:00Z",
      "published_by": "Amara Bello",
      "sha256": "5c0f1f0a7e4b1f7d2c9f6d4f0b7e1f7a90c1b6f3a2d8e4c5b6a7980f1e2d3c4b"
    }
  ]
}
```
