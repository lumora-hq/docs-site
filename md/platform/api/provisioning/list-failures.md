# ProvisioningService.ListFailures

Lists what an app didn’t take and what waits to be tried again. People whose account there should be closed come first.

`gRPC lumora.platform.v1.ProvisioningService/ListFailures`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `app_id` string | Empty for every app’s. |

## Reply

| Field | What it is |
|---|---|
| `failures` list of ProvisioningFailure | At most 200. |
| `total` int32 | How many there are. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### ProvisioningFailure

A person or a group that an app was not told of.

| Field | What it is |
|---|---|
| `app_id` string | The app’s id. |
| `app_name` string | The app’s name. |
| `user_id` string, one of these | A person. They may not be a member any more. |
| `group_id` string, one of these | A group. |
| `name` string | The name they have here, or else the one they have at the app. |
| `leaving` bool | Whether they are to have no account there, and may still have one. The app may still let them in: see to it there, if it cannot wait. |
| `problem` string | Why it failed. |
| `problem_at` timestamp | When that was. |
| `tries` int32 | How often it was tried. |
| `try_after` timestamp | When it is tried next. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/provisioning.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "app_id": "0199f3b8-2b30-7a4d-8e21-6f7081920a01"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ProvisioningService/ListFailures
```

Proto:

```
message ListProvisioningFailuresRequest {
  string church_id = 1;
  string app_id = 2;
}

message ListProvisioningFailuresResponse {
  repeated ProvisioningFailure failures = 1;
  int32 total = 2;
}
```
