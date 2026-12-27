# GetConnection

Says which church the key is for and what the key may do, with the church’s campuses.

`gRPC lumora.live.v1.LiveSessionService/GetConnection`

Any stream key · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `organization_id` string | The church’s id. |
| `church_name` string | The church’s name. |
| `key_name` string | What the church called the key. |
| `key_hint` string | The key’s last four characters, to tell keys apart. |
| `may_schedule` bool | Whether the key may create services. |
| `limited_to_live_event_id` string | The one service the key is limited to; empty for a church-wide key. |
| `campuses` list of Campus | The church’s campuses, in the church’s order. |
| `server_time` timestamp | The server’s clock, so that you notice when yours is wrong. |

## Errors

The reason is in the trailing metadata `lumora-live-reason`. The message is written for a person.

| Reason | What to do |
|---|---|
| `no-key` UNAUTHENTICATED | There is no `authorization`, or it isn’t a stream key. |
| `key-refused` UNAUTHENTICATED | The key is unknown or was revoked. Don’t ask again until someone gives you another. |
| `church-suspended` FAILED_PRECONDITION | The church is suspended on this server. |
| `unavailable` UNAVAILABLE | The server can’t answer now, or is stopping. Wait a little and try again. |

## Types

### Campus

One of the church’s campuses. One that is no longer used isn’t listed, though an older service may still name it.

| Field | What it is |
|---|---|
| `campus_id` string | Its id. |
| `name` string | What the church calls it. |
| `time_zone` string | An IANA time zone: “America/New_York”. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/live/v1/session.proto \
  -H "authorization: Bearer lumora_live_…" \
  watch.harborlight.example:443 \
  lumora.live.v1.LiveSessionService/GetConnection
```

Proto:

```
message GetConnectionRequest {}

message GetConnectionResponse {
  string organization_id = 1;
  string church_name = 2;
  string key_name = 3;
  string key_hint = 4;
  bool may_schedule = 5;
  string limited_to_live_event_id = 6;
  repeated Campus campuses = 7;
  google.protobuf.Timestamp server_time = 8;
}
```

Reply:

```
{
  "organization_id": "harbor-light",
  "church_name": "Harbor Light Church",
  "key_name": "Booth Mac",
  "key_hint": "q7xa",
  "may_schedule": true,
  "campuses": [
    {
      "campus_id": "downtown",
      "name": "Harbor Street",
      "time_zone": "America/Chicago"
    }
  ],
  "server_time": "2026-12-24T22:41:07Z"
}
```
