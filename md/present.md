# Get to know Present

Present runs the slides on the church’s Mac. Learn to use it, or build an app of your own that follows the service.

![Present during a service: the plan’s slides in groups at the left, the live slide and the next one at the right, with buttons for the next slide, black and clear.](/shots/present/window-live.webp)

## If you run the service

- [Move your songs over](/present/move-your-songs) from the program you use now, step by step.
- [Use AI help](/present/ai) to lay out lyrics, make sermon slides and find songs, on your own Mac.
- [Listen and show captions](/present/listening) while the service is on.
- [Help a speaker with Teach](/present/help-a-speaker): put their page on the screens, or let them draw on the slide.

## If you build an app

Present’s remote API lets your own app follow the service and, if someone allows it, control it. You can:

- See the live slide and the next one, the plan, the timers and the outputs, as they change.
- Move through the service, black the screens, or send a message to the stage.
- Search songs and scripture, and read or change the plan.
- Play a service’s moving backgrounds on another screen.
- Put a page someone writes on in front of the room, or let them draw over the slide.

## How it works

The API is gRPC over TLS 1.3, on the church’s own network. It listens on port `47520` once remote control is switched on. Nothing goes through a server of ours, and nothing works from outside the building.

An app is paired once, by a person at the Mac. After that it opens its own sessions. Each device has a role that says what it may do.

**Pair your app**

Someone at the Mac says yes and picks a role. [Pair an app](/present/pair-an-app) has the steps.

**Follow the service**

One stream carries everything a remote shows. [Follow the service](/present/follow-the-service) says how to stay right when the network isn’t.

**Send commands**

Only while the stream is live, and never later. Start with [GoToSlide](/present/api/presentation/go-to-slide).

## Use a client library

Two libraries do the pinning, the sessions and the safety rules for you. The code samples on each call use them.

| Library | For |
|---|---|
| `LumoraRemoteClient` | Swift, on iOS 18 and macOS 15 or later |
| `org.lumora.remote.client` | Kotlin, on Android |

For another language, generate a client from the `.proto` files and follow the rules on these pages. Each call’s own page shows its part of them.

**Words you will meet**

The API calls Present and its Mac “the desktop”, and the person at it “the operator”. Its “lease” is what the app’s own screens call control.

## Versions

`GetDesktopInfo` says which versions this copy of Present speaks. Use the highest you both know, which is now `2`, and send it in [OpenSession](/present/api/sessions/open-session). Fields may be added at any time, so ignore what you don’t know.
