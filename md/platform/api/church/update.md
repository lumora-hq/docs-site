# ChurchService.Update

Replaces the church’s name, time zone and contact. The id can’t be changed.

`gRPC lumora.platform.v1.ChurchService/Update`

Owner or administrator · One request, one reply

**Send all of them.** What you send replaces what was there. Read it, change what you want, and send everything back.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `expected_version` string, required | The `version` you read. |
| `name` string, required | 1 to 120 characters, on one line. |
| `time_zone` string, required | An IANA name, such as `America/New_York`. |
| `contact_email` string | Empty clears it. |
| `contact_phone` string | Empty clears it. |

## Reply

| Field | What it is |
|---|---|
| `church` Church | The church, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `VERSION_MOVED` ABORTED | Someone changed it since you read it. Read it again. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Church

A church, as those who run it see it.

| Field | What it is |
|---|---|
| `church_id` string | Its id, which never changes. It is in its addresses. |
| `name` string | Its name. |
| `time_zone` string | An IANA time zone name: “America/New_York”. |
| `contact_email` string | Where the church is reached about its server. May be empty. |
| `contact_phone` string | A phone number for the same. May be empty. |
| `status` ChurchStatus | Whether it is at work. |
| `version` string | What an Update names as `expected_version`. |
| `created_at` timestamp | When it was made. |
| `deletion_requested_at` timestamp | When the church’s deletion was asked for, if it has been. |
| `deletes_at` timestamp | When it will be deleted, unless that is called off. |
| `suspended_by` SuspendedBy | Who suspended it, if it is suspended. |

### ChurchStatus

Whether a church is at work.

| Value | What it means |
|---|---|
| `CHURCH_STATUS_UNSPECIFIED` 0 | Not set. |
| `CHURCH_STATUS_ACTIVE` 1 | At work. |
| `CHURCH_STATUS_SUSPENDED` 2 | Suspended. |

### SuspendedBy

Who suspended a church, and so who may turn it on again.

| Value | What it means |
|---|---|
| `SUSPENDED_BY_UNSPECIFIED` 0 | Not set: the church is not suspended. |
| `SUSPENDED_BY_OWNER` 1 | An owner of the church. An owner turns it on again (Resume). |
| `SUSPENDED_BY_OPERATOR` 2 | Whoever runs the server. Only they turn it on again. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/church.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c401a",
  "church_id": "harbor-light",
  "expected_version": "3",
  "name": "Harbor Light",
  "time_zone": "America/New_York",
  "contact_email": "hello@harborlight.example"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ChurchService/Update
```

Proto:

```
message UpdateChurchRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string expected_version = 3;
  string name = 4;
  string time_zone = 5;
  string contact_email = 6;
  string contact_phone = 7;
}

message UpdateChurchResponse {
  Church church = 1;
}
```

Reply:

```
{
  "church": {
    "church_id": "harbor-light",
    "name": "Harbor Light",
    "time_zone": "America/New_York",
    "contact_email": "hello@harborlight.example",
    "status": "CHURCH_STATUS_ACTIVE",
    "version": "4",
    "created_at": "2026-10-04T13:20:11Z"
  }
}
```
