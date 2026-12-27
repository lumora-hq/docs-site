# ListPublications

Lists what was published, latest first, and how far each has come.

`gRPC lumora.display.v1.SchedulingService/ListPublications`

Anyone logged in · One request, one reply

## Request

| Field | What it is |
|---|---|
| `limit` uint32 | How many, at most 200. 0: 50. |

## Reply

| Field | What it is |
|---|---|
| `publications` list of Publication | Latest first. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

## Types

### Publication

What was published once, and how far it has come.

| Field | What it is |
|---|---|
| `revision` string | Its id. |
| `group_ids` list of string | The groups it went to. |
| `note` string | What the person wrote. |
| `created_by` string | Who published it. |
| `created_at` timestamp | When it was published. |
| `activate_at` timestamp | When the screens change. Absent: as soon as each is ready. |
| `rollback_of` string | The revision whose content it brought back. Empty: none. |
| `state` RolloutState | How far the screens are, all together. |
| `targets` uint32 | How many screens should show it. |
| `staged` uint32 | How many have everything and wait for the time. |
| `active` uint32 | How many say that they show it. |
| `failed` uint32 | How many could not get it ready. They go on with what they had. |

### RolloutState

How far the screens are with a revision.

| Value | What it means |
|---|---|
| `ROLLOUT_STATE_UNSPECIFIED` 0 | Never used. |
| `ROLLOUT_STATE_ROLLING_OUT` 1 | Some screens have not said yet that they show it. |
| `ROLLOUT_STATE_PARTIAL` 2 | Some show it, and at least one failed. |
| `ROLLOUT_STATE_COMPLETE` 3 | Every screen has said that it shows it, or there was none to wait for. |
| `ROLLOUT_STATE_FAILED` 4 | None shows it, and at least one failed. |
| `ROLLOUT_STATE_SUPERSEDED` 5 | A later revision took its place first. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "limit": 10
}' \
  127.0.0.1:8490 \
  lumora.display.v1.SchedulingService/ListPublications
```

Proto:

```
message ListPublicationsRequest { uint32 limit = 1; }

message ListPublicationsResponse { repeated Publication publications = 1; }
```

Reply:

```
{
  "publications": [
    {
      "revision": "01943c9e-04b1-7a55-8f20-c7d913e86a71",
      "group_ids": [
        "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01",
        "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d02"
      ],
      "note": "The picnic",
      "created_by": "Ruth Adeyemi",
      "created_at": "2026-12-30T15:00:00Z",
      "activate_at": "2027-01-02T12:00:00Z",
      "state": "ROLLOUT_STATE_ROLLING_OUT",
      "targets": 5,
      "staged": 4
    },
    {
      "revision": "01943710-8c2d-7e19-a3b4-52f0e6d17c61",
      "group_ids": [
        "0193f0a2-6c1e-7d2a-9b41-5f0c2e7a1d01"
      ],
      "note": "New service times",
      "created_by": "Sam Ortega",
      "created_at": "2026-12-28T20:00:00Z",
      "state": "ROLLOUT_STATE_COMPLETE",
      "targets": 3,
      "active": 3
    }
  ]
}
```
