# The network

What Comms sends over the church’s network, and what a firewall or Wi-Fi has to let through.

## What has to get through

Every device talks to the Mac that runs the intercom, and never to another device.

| Port on that Mac | Over | For |
|---|---|---|
| `8690` | TCP | Joining, keys, cues and set-up, as gRPC over TLS |
| `8691` | UDP | All sound, as WebRTC |
| `5353` | UDP, multicast | Finding the intercom by itself, as `_lumora-comms._tcp` over Bonjour |

If multicast doesn’t get through, type the Mac’s address when you pair, or use the QR code or the link: they hold the address. Give that Mac a fixed address in your router then, because Bonjour is also how a device finds it again at a new one.

If macOS’s own firewall is on, let Lumora Comms accept connections.

## Wi-Fi

- **Leave the guest network to guests.** It often keeps devices from reaching each other.
- **Turn off client isolation** on the network the team uses. It does the same.
- **Put the intercom’s Mac on a cable.** All sound goes through it, so its Wi-Fi would carry everyone’s.
- **Walk the building with it** before a service, with the room full if you can.

None of this has been measured in a church yet.

## Delay

On one Mac, sound took about 30 ms from one station to another, and 50 ms with **Take away noise** on. Your headset and Wi-Fi add to that.

## Is it safe?

- Everything is encrypted between a device and the intercom. The intercom’s Mac passes the sound on, so it is that Mac you trust.
- A device remembers its intercom by a fingerprint, and won’t talk to another that says it is yours.
- The intercom checks who may hear and talk. A device can’t get around it.
- No sound is written to a disk or a log.
