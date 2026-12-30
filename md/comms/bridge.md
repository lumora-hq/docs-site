# Join another intercom

A bridge carries sound between your Lumora channels and an intercom the church already has, such as a wired Clear-Com.

**Tried with computed sound only**

No audio interface, cable or other intercom has ever been connected to it. Try it on a day without a service, and keep both intercoms working on their own.

## How it works

A bridge is a Mac in the rack with an audio interface. Each **line** of the bridge is one input and one output of that interface, tied to one Lumora channel. Whoever talks on the channel is heard on the other intercom, and the other way round.

- Lumora hears a line, not who is on it. People see **Clear-Com A** talking, never a name.
- Only sound crosses. Call lights and cues don’t, and nobody can call or cue a line.
- A line never hears another line, so sound can’t go round.
- It is the same Lumora Comms app. The Mac in the rack can also run the intercom, or be somebody’s station.

## What you need

| | |
|---|---|
| A Mac | On all the time, with Lumora Comms open. Its window may be closed |
| An audio interface | Balanced line inputs and outputs, set to 48 kHz. Turn off direct monitoring |
| On the other intercom | A 4-wire port, or a 2-wire to 4-wire converter for a party line |

**Never plug a party line into an audio interface**

Its cable carries about 30 volts beside the sound, and an audio interface isn’t made for that. Put a converter between them that takes the power off.

## Set it up

An administrator does the first step and the last on any Mac.

**Add the bridge**

Under **Set up**, go to **Bridges** and press **New Bridge…**. Give it the name people use for the other intercom, choose how many lines it has, and press **Add and Pair Its Computer…**.

**Pair the Mac in the rack**

Press **Copy Link** and send the link to that Mac. There, open Settings and find **Bridge on this Mac**. Press **Use This Mac as a Bridge…**, paste the link, and press **Pair This Mac**. The link works once, for ten minutes.

**Choose the audio interface**

Do this on the Mac in the rack too, under **Audio interface**. macOS asks whether Lumora Comms may use the microphone: it counts every input as one. The Mac’s own loudspeakers can’t be chosen. Unplug any others from the interface, because Comms can’t tell them from a line.

**Set each line**

Back in **Bridges**, choose a line. Give it a channel, its input and output, and whether it hears the channel, talks on it, or both. A channel can have only one line.

![Bridges, in Set up: the bridge Clear-Com with its lines, each with a channel and a level. Beside the list are the chosen line’s channel, input and output, levels and echo.](/shots/comms/bridge.webp)

## Get the levels right

- **Heard from** is how loud a line has to be before it is passed on. Set it above the hiss when nobody talks, and well below a voice. It begins at −45 dB.
- **In** and **Out** make the line louder or quieter, each way.
- **Send a Test Tone** plays on that line’s output for five seconds, to the other intercom only.
- **Two-wire line** is for a party line, which gives back what is sent to it. Without it, people hear their own echo. It begins at 15 dB, which is a careful guess: a lower number keeps more echo out, but people on the line then have to speak up while Lumora talks.

## In a service

Lines stand after the people in the Intercom, with a square picture. In [Diagnostics](/comms/when-something-is-wrong), each bridge has a card above the stations. An iPhone or iPad shows the lines too, under People.

| It says | What to do |
|---|---|
| **No audio interface** | Look at the interface’s cable and power, on the Mac in the rack |
| **Wrong sample rate** | Set the interface to 48 kHz in Audio MIDI Setup |
| **A line is left out** | The interface doesn’t have that input or output. Choose another in **Bridges** |
| **Lost touch** | See that the Mac in the rack is on, with Lumora Comms open. It joins again by itself |

A bridge can have 16 lines. Each counts as one of the 32 or so stations that Comms is made for. More than two at once haven’t been tried.

To take it off, press **Stop Being a Bridge…** on that Mac, or **Delete Bridge…** in **Bridges**. The two intercoms are apart at once.
