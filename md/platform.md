# Build on Platform

Platform is the server a church runs. It keeps the people, the messages and the schedule, and has a web console to run them from.

![The web console’s Media page: one message with three drafts that wait to be gone over, then the rest by month with their pictures](/shots/platform/media.webp)

## One server, five APIs

There is no central address. Each church has its own server, or shares one, and everything is under the church’s id. One port answers all of it.

| For | API | Where |
|---|---|---|
| Running the church: people, roles, campuses, services, settings | Admin API, `lumora.platform.v1`, gRPC | Here |
| Planning a service: times, run sheets and what is published | `lumora.plan.v1`, gRPC | Here, under [Plans](/platform/plan-a-service) |
| Bringing people in from a directory | SCIM 2.0, `/scim/v2/<church>` | Here, under “Directory” |
| Watching, and keeping the messages | JSON, `/api/v1` | [Watch](/watch) |
| Streaming a service from the booth | `lumora.live.v1`, gRPC | [Live](/live) |

The server can also [draft captions, chapters and titles](/platform/ai) from a recording, with models that run on it. It logs people in to a church’s other apps, by [OpenID Connect](/platform/log-in-with-lumora).

Harbor Light is an invented church that the examples use. Its id is `harbor-light`, and `watch.harborlight.example` stands for its server.

## Make a first call

You need [a token](/platform/get-a-token), and grpcurl or a gRPC library for your language. Run grpcurl in Platform’s own folder, where `proto` has the contracts. The server doesn’t describe itself by reflection.

```bash
grpcurl \
  -import-path proto -proto lumora/platform/v1/access.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{"church_id": "harbor-light"}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.AccessService/Get
```

[It answers](/platform/api/access/get) who you are and what you may do. For a server on your own computer, use `127.0.0.1:8480` and add `-plaintext`.

## What every call has

- **The church.** `church_id` is in every request. A token is for one church, and is refused at any other.
- **The token**, as metadata: `authorization: Bearer lw_at_…`.
- **A key for each change.** Make up an `idempotency_key`, such as a UUID, for each thing you change. If the answer gets lost, send the same call with the same key: it is done once.
- **The version you read.** An update carries it as `expected_version`. If someone changed the thing since, you get `VERSION_MOVED` and nothing is overwritten. Read it again and repeat your change.

Times are RFC 3339 in JSON, and lists that may be long come a page at a time. A request is at most 64 KiB.

## Who may do what

A person’s roles decide. Each call’s page says which it takes.

| Role | What it is for |
|---|---|
| Owner | Everything, and choosing the other owners |
| Administrator | People, campuses, logging in, connected apps and stream keys |
| Media manager | Messages, series, services and plans |
| Producer | Planning, scheduling, starting and ending services |
| Operator | Starting and ending services on the day, and reading what is published of their plans |
| Publisher | Publishing messages and taking them down |
| Viewer | Watching. The console calls this “Member” |

An owner or administrator may also do what the roles below them do.

**Staff roles need a second step**

A role other than viewer counts only once the person has passed a second step, such as a passkey or a code, with that login. It counts for 12 hours, unless the server says otherwise. Before that the answer is `SECOND_STEP_REQUIRED`.
