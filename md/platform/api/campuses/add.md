# CampusService.Add

Adds a campus.

`gRPC lumora.platform.v1.CampusService/Add`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `campus_id` string | 3 to 40 lower-case letters, digits and single hyphens, starting with a letter and not ending with a hyphen. Empty: the server makes one from the name. |
| `details` CampusDetails, required | What the church says of it. |

## Reply

| Field | What it is |
|---|---|
| `campus` Campus | The campus, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `ALREADY_EXISTS` ALREADY_EXISTS | The id or the name is taken. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `TOO_MANY_CAMPUSES` FAILED_PRECONDITION | A church has at most 100 campuses in use, and 500 with the retired ones. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### CampusDetails

What a church says of a campus.

| Field | What it is |
|---|---|
| `name` string | “Downtown”. 1 to 80 characters, one line. No two campuses in use have the same name, in any case. |
| `kind` CampusKind | Whether it meets in a building or online. |
| `time_zone` string, required | An IANA name, such as `America/New_York`. |
| `schedule` string | “Sundays at 10:30 AM”, in the church’s words. At most 120 characters; may be empty. |
| `color` string | The colour the Watch apps give it: “#1b2a4a”. Empty for the usual one. |
| `position` int32, one of these | Its place in the church’s order, from 0 to 9999, lowest first. Not set: Add puts it last, and Update leaves it where it is. |

### Campus

One of the church’s campuses.

| Field | What it is |
|---|---|
| `campus_id` string | Never changes: “downtown”. |
| `details` CampusDetails | What the church says of it. |
| `version` string | What Update names as `expected_version`. |
| `retired_at` timestamp | When it was retired. Not set for one in use. |
| `usage` CampusUsage | What still names it. Only for owners and administrators. |

### CampusKind

What a campus is.

| Value | What it means |
|---|---|
| `CAMPUS_KIND_UNSPECIFIED` 0 | Not set: a campus that meets in a building. |
| `CAMPUS_KIND_IN_PERSON` 1 | It meets in a building. |
| `CAMPUS_KIND_ONLINE` 2 | The online one. |

### CampusUsage

What names a campus.

| Field | What it is |
|---|---|
| `services_to_come` int32 | Scheduled services that name it and haven’t started. |
| `people_limited_to_it` int32 | People with a role that is limited to this campus and no other. Once it is retired, that role lets them make nothing new. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/campus.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c409a",
  "church_id": "harbor-light",
  "campus_id": "harborside",
  "details": {
    "name": "Harborside",
    "kind": "CAMPUS_KIND_IN_PERSON",
    "time_zone": "America/New_York",
    "schedule": "Sundays at 10:00 AM"
  }
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.CampusService/Add
```

Proto:

```
message AddCampusRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string campus_id = 3;
  CampusDetails details = 4;
}

message AddCampusResponse {
  Campus campus = 1;
}
```

Reply:

```
{
  "campus": {
    "campus_id": "harborside",
    "details": {
      "name": "Harborside",
      "kind": "CAMPUS_KIND_IN_PERSON",
      "time_zone": "America/New_York",
      "schedule": "Sundays at 10:00 AM",
      "position": 1
    },
    "version": "1",
    "usage": {}
  }
}
```
