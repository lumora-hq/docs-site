# Urgent messages

Words that take the place of everything on some screens for a while. They go up at once, without publishing.

**This does not replace an alarm**

Screens may be off, offline or out of sight. Never use this in place of the alarms, sirens or exit signs that the law requires. In danger, call the emergency services first.

## Two kinds

| Kind | Goes over | Who may start or end it |
|---|---|---|
| Message | Everything but an emergency message | An editor or an administrator |
| Emergency message | Everything | An administrator |

If two of a kind are on at once, screens show the one that began later.

![The Overrides page in the Mac app: a card for a message and one for an emergency message, the warning that this does not replace an alarm, and the message Please use the side doors, which is on in Lobby and Hallways and ends in 15 minutes.](/shots/display/message.webp)

## Put one up

Under **Overrides**, press **New Message…** or **Emergency Message…**. Write it, choose the screens and how long it stays, and press **Continue…**. It asks once more before it goes up.

In a script, [StartOverride](/display/api/scheduling/start-override) needs four things:

- **Words.** A title of up to 120 characters, a body of up to 500, or both. There are no pictures, so a screen has nothing to download first.
- **Screens.** Whole groups in `group_ids`, single screens in `device_ids`, or both.
- **An end.** `duration_seconds`, from a minute to a day. There is no message without an end.
- **A `request_id`.** A new UUID for each message. If the network fails and you send the same one again, no second message goes up.

A `reason` isn’t needed, and never shows on a screen. It is kept in the history for whoever looks back.

## Take it down

It goes away by itself when its time is over. The screen sees to that, even without a network. To end it sooner, press **End Now** (**End now** in the console), or call [CancelOverride](/display/api/scheduling/cancel-override) with its `id`.

**A screen that is offline**

It gets neither a new message nor word that one was ended early. It shows what it was told until the time it was given. Choose the shortest time that will do.

## See what is on

[ListOverrides](/display/api/scheduling/list-overrides) lists what is on now, and with `include_ended` also what was. To know which screens can hear you, look at `online` in [ListDevices](/display/api/fleet/list-devices).
