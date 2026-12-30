# Build on Watch

Watch is where a congregation watches services and messages. Its API is plain JSON, served by the church’s own server.

![A church’s own app on Apple TV: the service that is live now, with Watch live and From the start, and a row of messages to continue below.](/shots/watch/tvos-home.webp)

## Where it is

There is no central address. Each church has its own server, and everything it owns is under its id:

```
https://<the church’s server>/api/v1/churches/<church>/…
```

Harbor Light is an invented church that the examples use. Its id is `harbor-light`, and `watch.harborlight.example` stands for its server.

## Make a first call

```bash
curl https://watch.harborlight.example/api/v1/churches/harbor-light
```

What a church shows to everyone needs no login. That goes for [the catalogue](/watch/api/catalogue/get-catalogue), [search](/watch/api/catalogue/search-messages) and playing public messages.

To try it without a church, run Lumora’s own server on your computer. It listens on `http://127.0.0.1:8480`, and comes with Harbor Light as a sample.

## Log in for the rest

A request for something personal carries an access token:

```
Authorization: Bearer lw_at_…
```

A token is for one person at one church. A TV gets one [with a phone](/watch/log-in-on-a-tv). A church’s own tool can log in [with a password](/watch/api/login/log-in-with-password) where the church allows it.

**A wrong token is always refused**

A token that is unknown, has ended or is for another church gets `401`, even on a call that needs no login. That way an app knows to log in again.

## Who may do what

Anyone with an active membership is a member, and may watch what is for members. Staff have one or more roles:

| Doing this | Needs |
|---|---|
| Add and change messages, upload | Owner, administrator or media manager |
| Go over what AI drafted | Owner, administrator, media manager or publisher |
| Publish and take down | Owner, administrator or publisher |

Each page says which roles its call takes.

## How answers are written

- **Paths** in answers are relative to the server’s address, unless they are whole URLs.
- **Times** are RFC 3339, like `2026-12-13T17:30:00Z`.
- **Durations** are in milliseconds, in fields that end in `_ms`.
- **New fields** may appear at any time, so ignore what you don’t know. A change of meaning would get a new version, `/api/v2`.

The whole API is also one [OpenAPI file](/watch-api.json), for tools that read those.
