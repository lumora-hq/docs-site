# Set up a screen

Open a player on the screen, read the code it shows, and approve it. From then on it goes on by itself, even without a network.

## Choose a player

| Player | For | Good to know |
|---|---|---|
| Lumora Display on a Mac | A display on that Mac | Choose **This Mac**, then where to show it. The Mac adds itself, so there is no code. |
| The player for Linux | A screen that is always on, such as one on a small computer | Starts again by itself. Not tried on a Raspberry Pi yet. |
| A web browser, at `/kiosk/` | A quick try, or a screen someone looks after | The browser may forget what it stored, and nothing opens it again if it closes. |

The browser player needs `https://`, or a server on the same computer. The Mac app’s server has neither for other computers, so there, use another Mac with Lumora Display or the Linux player.

**With the server on a Mac**

It is reached from that Mac only until someone turns on **Let other screens connect**, under **This Mac** or in Settings. The app then shows the address to give to the other screens. What they say to each other isn’t encrypted, so do this on a network you trust.

## Add it

**Start the player**

In a browser, open `/kiosk/` at the server’s address. On Linux, give the player the address:

```bash
lumora-display-player --server https://display.harborlight.example
```

It shows a code of six letters and numbers. The code lasts ten minutes, then a new one comes.

**Enter the code**

In the Mac app or the console, an administrator goes to **Screens**, presses **Add Screen** and types the code. It says what kind of player shows the code, so you can see that it is the right one.

**Name it and pick a group**

Screens in a group show the same thing at the same time. The new screen gets what was last published to its group.

In a script, the last two steps are [FindEnrollment](/display/api/fleet/find-enrollment) and [ApproveEnrollment](/display/api/fleet/approve-enrollment).

## When the network is gone

A screen keeps all it needs on its own disk. Without the server it goes on with its playlists, and its schedules still begin and end on time. A message that was put up still ends when it should. When the server is back, the screen asks what is new.

## See how screens are doing

**Health** lists every screen, those with trouble first. In a script, [ListDevices](/display/api/fleet/list-devices) gives each screen’s state and its last report. A screen is `online` when the server heard from it in the last 45 seconds.

![The Health page in the Mac app. Three screens to look at: one offline for 5 hours, one whose video stopped, one with little storage left. Four screens are well.](/shots/display/health.webp)

In the Mac app, choose a screen under **Screens**. **Show Its Name on It** tells you which one it is, and **Start Its Picture Again** helps when a picture is stuck.

In a script, send it `COMMAND_KIND_IDENTIFY` with [SendCommand](/display/api/fleet/send-command), and it shows its name for ten seconds. `COMMAND_KIND_RELOAD` starts its picture again. `COMMAND_KIND_REBOOT` restarts the computer, if the player was allowed to.

## Move it, or remove it

[SaveDevice](/display/api/fleet/save-device) gives a screen another name or group. In a new group it shows what that group shows, without publishing again.

[RevokeDevice](/display/api/fleet/revoke-device) removes a screen for good. The next time it reaches the server, it clears its content and shows a new code.
