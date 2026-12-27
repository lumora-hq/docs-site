# ListAudit

Lists what was done and by whom, newest first.

`gRPC lumora.display.v1.FleetService/ListAudit`

Anyone logged in · One request, one reply

## Request

| Field | What it is |
|---|---|
| `limit` uint32 | How many, at most 1,000. 0: 100. |

## Reply

| Field | What it is |
|---|---|
| `entries` list of AuditEntry | Newest first. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

## Types

### AuditEntry

Something that was done.

| Field | What it is |
|---|---|
| `id` string | Its id. |
| `at` timestamp | When. |
| `actor` string | Who did it. |
| `action` string | What was done, as `layout.save` or `device.approve`. |
| `subject_id` string | The id of what it was done to. |
| `summary` string | The same in words for people. It never holds a secret. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "limit": 20
}' \
  127.0.0.1:8490 \
  lumora.display.v1.FleetService/ListAudit
```

Proto:

```
message ListAuditRequest { uint32 limit = 1; }

message ListAuditResponse { repeated AuditEntry entries = 1; }
```

Reply:

```
{
  "entries": [
    {
      "id": "01943cb0-3e15-7c42-b9d6-7f08a2c4e5b2",
      "at": "2027-01-03T15:10:00Z",
      "actor": "Sam Ortega",
      "action": "override.start",
      "subject_id": "01943ca4-6fd2-7b83-92c5-0b7e4a1d8f91",
      "summary": "Put up a message: \"Please use the side doors\" (Rain)"
    }
  ]
}
```
