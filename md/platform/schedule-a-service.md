# Schedule services

From a script, with a list you keep somewhere else.

![The console’s Services page: seven services coming up on four days, with one service’s time, campus and audience in a sheet beside the list](/shots/platform/services.webp)

You need [a token](/platform/get-a-token) of a producer, media manager, administrator or owner.

## Schedule one

[Schedule](/platform/api/services/schedule) needs a title, who may watch, and when it starts:

```bash
grpcurl \
  -import-path proto -proto lumora/platform/v1/live_event.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
    "idempotency_key": "new-year-9",
    "church_id": "harbor-light",
    "live_event_id": "new-year-9",
    "details": {
      "title": "New Every Morning",
      "visibility": "VISIBILITY_PUBLIC",
      "scheduled_at": "2027-01-03T09:00:00-05:00",
      "campus_ids": ["downtown"]
    }
  }' \
  watch.harborlight.example:443 \
  lumora.platform.v1.LiveEventService/Schedule
```

- **Choose the id yourself**, from the date for example. A script that runs twice then can’t make the service twice.
- **Give the time with its offset**, or in UTC. The church’s time zone is only for showing it.
- **Campuses** are named by id. [List them](/platform/api/campuses/list) first. A service with none is for the whole church.
- **A retry** with the same `idempotency_key` and the same fields gets the first answer again.

## Change one

[Read it](/platform/api/services/get), change its `details`, and [send all of them back](/platform/api/services/update) with its `version` as `expected_version`. A field you leave out is cleared.

If you get `VERSION_MOVED`, someone changed it in the console meanwhile. Read it again before you decide.

## Call one off

[Cancel](/platform/api/services/cancel) works until the service has begun. Cancelling twice does no harm.

## Say what happens in it

A service says when people may watch. For the songs, the readings and how long each part takes, [make a plan](/platform/plan-a-service). A plan can link to the service, and changes nothing about it.

## On the day

You don’t have to do anything. When Lumora Live sends its stream, the service goes live, and when the stream stops, it ends. [Start](/platform/api/services/start) and [End](/platform/api/services/end) are there for someone who wants to say so by hand.
