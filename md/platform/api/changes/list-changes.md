# AuditService.ListChanges

Lists who changed what at the church, newest first. Things that changed nothing, such as someone logging in to an app, are left out.

`gRPC lumora.platform.v1.AuditService/ListChanges`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `page_size` int32 | How many to answer with: 50 if not set, and 100 at most. |
| `page_token` string | `next_page_token` of the page before. |

## Reply

| Field | What it is |
|---|---|
| `changes` list of Change | The changes, newest first. |
| `next_page_token` string | Asks for the page after this one. Empty on the last. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Change

One change. A field that it has nothing for is empty.

| Field | What it is |
|---|---|
| `change_id` string | The change’s id. |
| `occurred_at` timestamp | When it happened. |
| `by` Actor | Who made it. |
| `action` string | What was done, such as `member.set_roles`. Later versions add more: show one you don’t know by this name. |
| `subject_id` string | The campus, group, connected app, provider, directory, stream key or service that was changed: `action` says which. |
| `person` ChangedPerson | The person who was changed, put in a group or given an app. |
| `group_id` string | The group that an app was given to or taken from, or that was tried there again. |
| `name` string | What the subject was called from then on, where the record says: a campus’s, group’s, app’s, directory’s, key’s or speaker’s name, or a title. |
| `former_name` string | What a group was called before. |
| `roles` list of Role | The roles someone was invited with, or has from then on. |
| `former_roles` list of Role | The roles they had before. |
| `at` timestamp | When a service starts, or the church will be deleted. |
| `on` bool, one of these | Whether it was turned on: login with email and password, a key’s leave to schedule services, a directory, the accounts Lumora keeps in an app, or someone in the directory that says so. Of an export: whether it holds watch history. |
| `part` string | Which of its kind it was: a draft’s (“captions”), an AI task (“translations”), or a message’s state from then on (“scheduled”). |

### Actor

Who made a change.

| Field | What it is |
|---|---|
| `kind` ActorKind | What kind of thing made it. |
| `id` string | A person’s user id, or a stream key’s or a directory’s id. Empty for the others. |
| `name` string | What a person or a directory is called now. Empty for someone who has no role at the church any more, whom it is not told of, and for a directory that was removed. |

### ChangedPerson

A person a change is about.

| Field | What it is |
|---|---|
| `user_id` string | The person’s id. |
| `name` string | What they are called now. Empty for someone who has left. |

### Role

What someone may do at a church.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Not set. |
| `ROLE_OWNER` 1 | Everything, and chooses the other owners. |
| `ROLE_ADMINISTRATOR` 2 | Runs the church: people, campuses, logging in and stream keys. Also everything the roles below do. |
| `ROLE_MEDIA_MANAGER` 3 | Looks after messages, series and services. |
| `ROLE_PRODUCER` 4 | Schedules, starts and ends services. |
| `ROLE_OPERATOR` 5 | Starts and ends services on the day. |
| `ROLE_PUBLISHER` 6 | Publishes messages, and takes them down. |
| `ROLE_VIEWER` 7 | Logs in to watch. Enough for someone with no work here. |

### ActorKind

What kind of thing made a change.

| Value | What it means |
|---|---|
| `ACTOR_KIND_UNSPECIFIED` 0 | Something this version has no name for. |
| `ACTOR_KIND_PERSON` 1 | Someone with an account. |
| `ACTOR_KIND_STREAM_KEY` 2 | Lumora Live, with one of the church’s stream keys. |
| `ACTOR_KIND_OPERATOR` 3 | Whoever runs the server, with `lumora-admin`. |
| `ACTOR_KIND_SERVER` 4 | The server by itself. |
| `ACTOR_KIND_DIRECTORY` 5 | A connected directory. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/audit.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "page_size": 2
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.AuditService/ListChanges
```

Proto:

```
message ListChangesRequest {
  string church_id = 1;
  int32 page_size = 2;
  string page_token = 3;
}

message ListChangesResponse {
  repeated Change changes = 1;
  string next_page_token = 2;
}
```

Reply:

```
{
  "changes": [
    {
      "change_id": "0199f3d0-8190-73a4-9381-c5d6e7f80901",
      "occurred_at": "2026-12-27T20:21:46Z",
      "by": {
        "kind": "ACTOR_KIND_PERSON",
        "id": "0199f3a2-7c41-7d08-9a51-2f6f0f6b1c01",
        "name": "Ruth Alvarez"
      },
      "action": "ingest_key.create",
      "subject_id": "0199f3bc-3c40-7e5f-9d31-708192a3b401",
      "name": "Booth Mac",
      "on": true
    }
  ],
  "next_page_token": "…"
}
```
