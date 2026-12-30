# Run it on a computer

The server, its database and the web console on one machine, with Docker Compose.

You need Docker, and a copy of Platform’s folder. It works on Linux, and on a Mac with Docker Desktop.

**Write the settings**

```bash
cd deploy/compose
cp .env.example .env
chmod 600 .env
```

In `.env`, choose a `POSTGRES_PASSWORD`. To try it on this computer alone, with the console, set these too:

```bash
LUMORA_PUBLIC_URL=http://localhost:8480
COMPOSE_PROFILES=console
LUMORA_CONSOLE_URL=http://localhost:8481
```

**Start it**

```bash
docker compose up -d --build
curl http://127.0.0.1:8480/healthz
```

The first start builds the server, which takes a few minutes. When it is up, the second line answers `{"status":"ok"}`.

**Make a church and its owner**

```bash
docker compose exec server lumora-admin church create \
  --id harbor-light --name "Harbor Light" \
  --time-zone America/New_York \
  --owner-email you@example.org --owner-name You
```

It asks for a password for the owner. The id is for good, so choose it with care.

**Log in**

Open `http://localhost:8481` and log in as the owner. The first time, it asks you to set up a second step: codes from an app on your phone, or a passkey.

## Ports

| Port | For |
|---|---|
| 8480 | Every API, the login pages and the media. Plain HTTP |
| 8481 | The web console. Only this computer can reach it |
| 9710 (UDP) and 1935 | Streams from Lumora Live, by SRT and RTMP |
| 1936 | The same by RTMPS, once you give it a certificate |

## Mail

Invitations and links go by mail, through a mail server you name in `.env`. Without one, the server writes each message to its log, link and all. That is fine for a try. Anyone who can read the log can use the link.

```bash
docker compose logs server
```

## Put it on the internet

The server speaks plain HTTP. Put a proxy with TLS in front of it, and set `LUMORA_PUBLIC_URL` to the address people use. The Admin API is gRPC, so the proxy must pass HTTP/2 on to the server. With Caddy:

```
watch.harborlight.example {
    reverse_proxy h2c://127.0.0.1:8480
}
console.harborlight.example {
    reverse_proxy 127.0.0.1:8481
}
```

Over the internet, stream by RTMPS. SRT and RTMP would show the stream key to anyone on the way.

On a server with many churches, each one’s console can have [an address of its own](/platform/use-the-console#an-address-for-each-church).

## Let it draft captions

The server can draft captions, chapters and more from a recording, once you [give it the models](/platform/ai#give-the-server-the-models). It has none to begin with, and does without.

## Keep copies

The church’s data is in Docker volumes: `db` for the database, `media` for recordings, and `keys` for the server’s keys. Back up all three, and keep the keys apart from the database.
