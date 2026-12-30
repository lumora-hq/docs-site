# How to stream your church service to your own server

Send the service from Lumora Live to a server that belongs to your church, and let people watch it in your church’s own TV app.

**You can’t get the server yet**

Neither Lumora Live nor the server has been released, and no church has streamed a service this way so far. This guide shows how it works today, so that you can see what it would take.

## What you’ll have at the end

![A church’s own app on Apple TV. The service The Light Has Come is live from Downtown, with buttons to watch it live or from the start, and earlier messages below.](/shots/watch/tvos-home.webp)

## What you need

| | |
|---|---|
| **Lumora Live** | On a Mac, with your cameras and sound in it. |
| **A server** | A Linux computer with Docker: one you rent, or one of your own. |
| **A name on the internet** | Such as `watch.harborlight.example`, and someone who can change its DNS. |
| **Your church’s TV app** | People watch in it. [One is made for each church](/watch/church-app). |
| **Someone who knows servers** | Steps 1 and 2 need the command line. The others don’t. |

**Think about the connection first.** Everyone who watches gets their own copy of the stream from the server. At 6 megabits a second, 50 people need 300. Most churches can’t send that much from their own building, so a rented server is often the better place.

## Step by step

**Start the server**

Follow [Run it on a computer](/platform/run-it). At the end you have a church, its owner, and the web console to log in to.

**Put it on the internet**

Point the name at the server, and put a proxy with TLS in front of it. [An example with Caddy is here](/platform/run-it#put-it-on-the-internet).

The stream itself doesn’t go through the proxy. It comes straight to the server by RTMPS, which needs a certificate too:

- Put `certificate.pem` and `key.pem` for the same name in the folder `deploy/compose/tls`. The server runs as user 10001, which must be able to read them.
- In `.env`, take the `#` off the four lines about RTMPS:

```bash
LUMORA_RTMPS_PORT=1936
LUMORA_INGEST_RTMPS=0.0.0.0:1936
LUMORA_INGEST_TLS_CERTIFICATE=/var/lib/lumora/tls/certificate.pem
LUMORA_INGEST_TLS_KEY=/var/lib/lumora/tls/key.pem
```

- Let port 1936 through the firewall, then run `docker compose up -d`.

When the certificate is renewed, put in the new files and restart the server.

**Schedule the service**

In the console, open **Services** and choose **Schedule a service**. Give it a title, a day and a time, and say who can watch. It shows in your church’s app from then on, with a countdown.

![The console’s Services page: the services coming up, and beside the list one service with its time, its campus, who can watch and when the doors open.](/shots/platform/services.webp)

**Make a stream key**

Open **Stream keys** and choose **New key**. Name it after the Mac it is for, leave it at **Any service**, and press **Make the key**.

It is shown once. Copy it straight to that Mac. Anyone who has it can stream as your church, so don’t send it in an ordinary message.

**Connect Live**

In Live, open **Set up › Destinations**, press **Add a destination…** and choose **Lumora Watch**. Type the server’s address without the key, such as `rtmps://watch.harborlight.example:1936/live`. Then paste the key and press Return.

Under **Service on the Lumora server**, touch **Choose…** and pick the service. [More about this](/live/stream-to-watch).

**Go live**

A service takes a stream from two hours before it starts. In **Produce**, check the destination, then press **Go live…**. Open the church’s app on a TV and see that it is there.

When you end the stream, the service ends too. The recording becomes a message under **Media** in the console, and nobody sees it until someone publishes it.

![Live’s Produce view: at the right, the time on air, a button to end the stream, and the destinations Lumora Watch and YouTube, both live.](/shots/live/produce.webp)

## Before the first service

- [ ] You have streamed a test service as long as a real one, with **Who can watch** set to **Anyone with the link**
- [ ] Someone has watched it from outside the church’s network
- [ ] The Mac that streams is on a cable, not on Wi-Fi
- [ ] The server has room for the recordings
- [ ] You have a second place to stream to, such as YouTube. Live can send to both at once.

## If something is wrong

**Live can’t reach the server**

Check the address: it begins with `rtmps://` and ends with `:1936/live`. Then check that port 1936 is open in the firewall, and that the certificate is for this name and hasn’t run out.

**The key isn’t accepted**

It was mistyped, or someone revoked it. Make a new one under **Stream keys** and paste it in Live. A key can’t be shown again.

**Live can stream, but doesn’t list the services**

Live asks for them over HTTPS, through your proxy. The proxy has to pass HTTP/2 on to the server. You can stream all the same: the server picks the service nearest now.

**The picture stops and starts for people at home**

The server sends everyone the picture just as Live made it, with no smaller version for slow connections. Lower the bitrate in Live, under **Set up › Encoding and recording**. If it happens to everyone at once, the server’s own connection may be full.

**The connection dropped during the service**

Live connects again by itself. If it is back within 30 seconds, people stay on the same stream, and the recording goes on in the same file.

## What to do next

- [Show lyrics on the stream](/live/lyrics-on-a-livestream). The words of the songs, over the camera.
- [Let the server draft captions](/platform/ai). And chapters, from the recording.
- [Keep copies](/platform/run-it#keep-copies). What to back up, and what to keep apart.
