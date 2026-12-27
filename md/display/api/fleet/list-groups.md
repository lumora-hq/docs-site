# ListGroups

Lists the screen groups, by name.

`gRPC lumora.display.v1.FleetService/ListGroups`

Anyone logged in · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `groups` list of ScreenGroup | All of them, by name. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

## Types

### ScreenGroup

Screens that show the same thing at the same time.

| Field | What it is |
|---|---|
| `id` string | The group’s id. Empty: makes a new one. |
| `name` string, required | What people call it, at most 120 characters. |
| `revision` uint64 | Goes up by one at each change. When you change the group, send the one you read. |
| `campus` string | Where it is, for a church with more than one place. |
| `time_zone` string, required | As `America/Chicago`. Schedules and clocks go by it. |
| `visibility` Visibility, required | Who sees these screens. |
| `default_playlist_id` string | The usual playlist, for when no schedule plays. Empty: the built-in welcome. |
| `updated_at` timestamp | When it was last changed. The server sets it. |
| `follow` ServiceFollow | How they follow a service in Lumora Present. Absent: they don’t. |

### Visibility

Who may see something: a layout, or a group’s screens.

| Value | What it means |
|---|---|
| `VISIBILITY_UNSPECIFIED` 0 | Not allowed. |
| `VISIBILITY_PUBLIC` 1 | Everyone who comes in. |
| `VISIBILITY_STAFF` 2 | Staff and volunteers. |
| `VISIBILITY_PRIVATE` 3 | Only the few it is meant for. |

### ServiceFollow

What a group’s screens show around a service. [Follow Lumora Present](/display/follow-present) says how it works.

| Field | What it is |
|---|---|
| `enabled` bool | Whether they follow at all. |
| `rules` list of ServiceRule | What to show when, at most 40. |

### ServiceRule

What to show at one time of the service.

| Field | What it is |
|---|---|
| `moment` ServiceMoment, required | When this holds. |
| `item` string | For `SERVICE_MOMENT_ITEM`: words from the item’s title or from the heading above it. Capitals don’t matter. |
| `playlist_id` string, one of these | A playlist to show. |
| `live_slides` bool, one of these | Always `true`: shows the slide that is on, over the whole screen. |

### ServiceMoment

A part of the service.

| Value | What it means |
|---|---|
| `SERVICE_MOMENT_UNSPECIFIED` 0 | Not allowed. |
| `SERVICE_MOMENT_BEFORE` 1 | Before it, while people come in. |
| `SERVICE_MOMENT_DURING` 2 | While it is on. |
| `SERVICE_MOMENT_AFTER` 3 | The hour after it. |
| `SERVICE_MOMENT_ITEM` 4 | While `item` is on. It goes before the other three. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  127.0.0.1:8490 \
  lumora.display.v1.FleetService/ListGroups
```

Proto:

```
message ListGroupsRequest {}

message ListGroupsResponse { repeated ScreenGroup groups = 1; }
```

Reply:

```
{
  "groups": [
    {
      "id": "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
      "name": "Lobby",
      "revision": "3",
      "campus": "Harbor Street",
      "time_zone": "America/Chicago",
      "visibility": "VISIBILITY_PUBLIC",
      "default_playlist_id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e12",
      "follow": {
        "enabled": true,
        "rules": [
          {
            "moment": "SERVICE_MOMENT_BEFORE",
            "playlist_id": "0193f0c8-5a30-7be1-a4d7-3c61f8092e11"
          },
          {
            "moment": "SERVICE_MOMENT_DURING",
            "live_slides": true
          }
        ]
      }
    }
  ]
}
```
