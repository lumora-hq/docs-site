# Back it up

What the intercom keeps, where it is, and what is lost without it.

## What is kept

On the Mac that runs the intercom, in your own Library folder:

```
~/Library/Application Support/Lumora Comms/edge
```

| File | What is in it |
|---|---|
| `comms.db` | Channels, people, what each may do, bridges, paired devices, and a list of the changes made |
| `certificate.pem`, `key.pem` | What devices know the intercom by |
| `admin.token` | What makes this Mac an administrator |

Who is there, calls, cues and which camera is live aren’t kept. Neither is any sound.

## Make a copy

Time Machine copies this folder with the rest of your Mac. For a copy of your own, quit Lumora Comms first, then copy the whole `edge` folder.

**Keep the copy to yourself**

Whoever has these files can pass for your church’s intercom. Keep them as you would keep a key to the building.

If the certificate and key are lost, every device has to be [paired again](/comms/pair-a-device).

## Leave the intercom

**Leave This Intercom…** makes a device forget it. To come back, it needs a new code. On the Mac that runs the intercom, it also ends the intercom for everyone.
