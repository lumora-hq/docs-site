# Start on a Mac

The Mac app has the server and a player inside. Open it, name the church, and you can make screens.

You need a Mac with Apple silicon and macOS 15 or later. If other screens will use it, it has to stay on, with the app open. Closing the window is fine: the screens go on until you quit.

## Set it up

**Say who you are**

Fill in **Name of the church**, **Time zone**, your name, your email and a password, and press **Set Up**. You are its first administrator. The email is only for logging in, and nothing is sent to it.

If your church has a server already, choose **Connect to our church’s server** instead and type its address.

**Begin with what is there**

You get a group called Lobby, with a Welcome layout and playlist. Change them, or make your own.

**Show it on this Mac**

Choose **This Mac** at the bottom of the sidebar, then a display or **In a window**. The display stays awake, and the app shows it again the next time it opens.

**Publish**

Press **Publish** at the top. [What happens then](/display/publish).

## Find your way

| Page | What you do there |
|---|---|
| **Screens** | Add screens, put them in groups, and see what each shows |
| **Layouts**, **Playlists**, **Schedules** | Make what is shown, and say when |
| **Assets** | Keep pictures and videos |
| **Health** | See which screens need a look |
| **Overrides** | Put up an urgent message |
| **Brand** | Set the church’s colours, logo and typefaces |
| **Activity** | See who changed what |
| **People** | Invite people. Only administrators have it |

- **⌘K** finds a page, a layout or something to do.
- **⌘[** and **⌘]** go back and forward, as in a browser. So do the arrows at the top. While a part of a layout is chosen, the two keys move that part behind or before the others.
- **⌘1** to **⌘9** go to the first nine pages.

## Let other screens connect

At first, only this Mac reaches its server. Turn on **Let other screens connect**, under **This Mac** or in Settings, and give the address it shows to [other screens](/display/set-up-a-screen) and to people on [Macs of their own](/display/people). What they send isn’t encrypted, so do this on a network you trust.

## Back it up

The church’s content, its accounts and its files are in one folder:

```
~/Library/Application Support/Lumora Display
```

Quit the app, then copy the folder whole. **Show the Data in Finder**, in Settings, opens it. The database is a single SQLite file in there, so no other program is needed.

**Keep the copy to yourself**

It has the keys that screens know the server by. Without them, every screen has to be added again.

## After a restart

The app doesn’t open by itself when the Mac starts. Add it under System Settings › General › Login Items.
