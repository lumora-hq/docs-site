# When something is wrong

Comms says what is wrong, why, and what helps. Here is what to do about the common cases.

## Look at Diagnostics first

Directors and administrators have it on the Mac. What is wrong with that Mac comes first, then any [bridge](/comms/bridge), then the stations that need a look. Each has the likely cause.

![Diagnostics with a bridge that is well and four stations to look at: one lost touch, one has no sound, one breaks up with 7% loss, and one uses a Bluetooth headset. Each has its cause, and some a button to tell that person.](/shots/comms/diagnostics.webp)

| It shows | Fine | Look into it | Bad |
|---|---|---|---|
| Round trip: how long sound takes to the intercom and back | Under 60 ms nobody notices | From 120 ms | From 200 ms people speak over each other |
| Loss: how much goes missing | Under 1% | From 1% | From 5% words go missing |

Comms goes by the last ten seconds, so one bad moment is nothing.

## Warnings on your own Mac

Everyone gets a message when their own sound is late or breaks up, or when their Mac has too much to do. **What Helps** opens the cause and what to do. While it lasts, a button with the number of problems stays at the top of the window. Beside it is how busy this Mac is.

| On this Mac | Look into it | Bad |
|---|---|---|
| Processor | From 85% | From 95% |
| Memory | From 90% | From 95% |

![Diagnostics on a Mac with too much to do: cards say that the Mac can hardly keep up and is short of memory, with the cause, the steps to take, and the button Open Activity Monitor.](/shots/comms/warnings.webp)

Some causes have a button that helps. Nothing is changed until you press it.

| Button | What it does |
|---|---|
| **Use** and the name of a headset | Changes from Bluetooth to a headset with a cable that is on this Mac |
| **Turn Off Noise Reduction** | Your voice comes about 20 ms sooner, and the Mac has less to do. The room is heard more |
| **Join Again** | Leaves and joins at once. You hear nothing for a few seconds |
| **Tell** and a name | Sends that person a cue with what to do |
| **Open Activity Monitor** | Shows what uses the Mac the most |

A director sees how late every station is, but not how busy the other Macs are.

## Common cases

| What happens | What to do |
|---|---|
| The intercom isn’t in the list | Be on the church’s Wi-Fi, not the one for guests. Check that the intercom’s Mac is on, with Lumora Comms open. If it still isn’t there, type its address. |
| The intercom doesn’t answer | The app keeps trying by itself. Check the same things. |
| The code isn’t right, or too old | Ask for a new one. A code works once, for ten minutes. |
| You can listen, but not talk | See whether you are muted, whether the key says **You listen here**, and whether the microphone is allowed in the system’s settings. |
| You hear nobody | Look at the headset in the bar at the bottom, and at the loudspeaker and volume on the channel’s key. |
| A new channel has no one on it | [Give it to people](/comms/channels-and-people#who-may-talk), and to yourself. |
| Words break up for one person | Move nearer to the Wi-Fi, or use a cable. |
| Words break up for everyone | Look at the network and at the intercom’s Mac: it may have too much to do. Put it on a cable, and quit what you don’t need. |

## AI suggestions

They are off until you choose a service in Settings, under **AI suggestions**. All the rest of Diagnostics works without one.

| Choice | Where it goes |
|---|---|
| **Apple Intelligence, on this Mac** | Nowhere. It needs macOS 26 or later, with Apple Intelligence on |
| **OpenAI, Ollama or alike** | To the address you give. With Ollama on the same Mac, it stays there |
| **Claude, with your key** | To Anthropic, or the address you give |

With a key of your own, that account may be charged for each question. The key is kept in the Mac’s keychain, and goes to that address only.

Press **Ask…** in Diagnostics. You see the text first, and it goes when you press **Send**. It has measurements, and no names of people, channels or devices. The answer is only words and can be wrong. It changes nothing by itself.

![The card AI suggestions in Diagnostics, with the text that would be sent: measurements of the Mac and the stations, without names. Beside it are Cancel and Send.](/shots/comms/suggestions.webp)

Claude and OpenAI haven’t been tried with a real account yet, only with stand-ins.
