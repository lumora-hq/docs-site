# Stream to Watch

Send the service to the church’s own server, and choose which service it is, so that it reaches the right place in Watch.

## Before you start

You need a stream key from the church’s Lumora server. It starts with `lumora_live_` and is shown once, when it is made.

## Do it

**Add the destination**

In **Set up › Destinations**, add **Lumora Watch**. Type the server’s address without the key, such as `rtmps://watch.yourchurch.org:1936/live`, then paste the key. Live keeps the key in the Mac’s keychain and never in the show’s file.

**Choose the service**

Under **Service on the Lumora server**, touch **Choose…**. The list goes from twelve hours ago to two weeks ahead. If your church lets this key schedule, **New service…** makes one here.

**Go live**

Produce shows where the stream will go, under the destination’s name. Check it, then press **Go live…**.

**If you choose nothing**

With **Let Lumora pick**, the server sends the stream to the service nearest now: one that is already on, or one that starts within two hours. With none near, the stream is still recorded.

## Which address to use

Use RTMPS across the internet, because it protects the key on the way. SRT and plain RTMP show the key to anyone who can listen on the network, so keep those for the church’s own network.

## When the server can’t be reached

Live says so, and goes on. The stream still carries the key and the service you chose. Live asks the server again by itself.

## When a stream is refused

| What Live says | What to do |
|---|---|
| The service is over or was cancelled | Choose another. |
| It doesn’t take a stream yet | A service takes one from two hours before it starts. |
| Another encoder is streaming to it | Stop the other one, or choose another service. |
| The key isn’t accepted | Ask whoever looks after the server for a new key. |
