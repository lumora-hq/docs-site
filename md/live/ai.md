# Let Live help

Live can take noise out of a microphone, suggest the next camera, draft a name strap, follow a speaker, hide faces and explain a problem.

Everything here is off until the lead switches it on. It runs on the Mac, and there is nothing to download. Live never puts a scene or a name on the programme by itself: a person takes it.

| It can | Switch it on in |
|---|---|
| [Take noise out of a microphone](#take-noise-out-of-a-microphone) | **Set up › Audio**, or the channel’s sound settings in the mixer |
| [Suggest the camera for whoever speaks](#suggest-a-camera) | **Set up › Scenes** |
| [Draft a name strap](#draft-a-name-strap) | **Set up › Overlays** |
| [Keep a person framed](#keep-a-person-framed) | **Set up › Sources** |
| [Hide faces](#hide-faces) | **Set up › Sources** |
| [Explain a problem](#explain-a-problem) | **Health**, in the toolbar |

A volunteer sees the suggestions and can use them, but can’t switch any of this on or off.

**Not yet used in a church**

These have been tried with recordings and sample footage, not yet in a real service. Try them at a rehearsal first.

## Take noise out of a microphone

Choose the channel and switch on **Noise cleanup**. It takes out steady noise, such as fans, air conditioning and hiss. **Mains hum** takes out the hum of the power supply: choose 50 or 60 Hz, whichever your country uses. **At most** says how far the noise may be turned down.

![Set up, at Audio, with the worship leader’s microphone chosen. At the right Noise cleanup is on, at most 24 dB, with 50 Hz mains hum. It shows that it takes 18 dB away now and costs 20 ms and 0.3% of one core.](/shots/live/noise-cleanup.webp)

Leave it off on a microphone that is already clean, where it costs the voice a little. It does little for a room’s echo. The sound comes 20 ms later; a sync offset of 20 ms or more already takes that in.

## Suggest a camera

**Pair a scene with a microphone**

Choose the scene that shows the speaker. Under **Suggest when someone speaks**, choose their **Microphone**. Do this for each speaker.

**Switch it on**

Switch on **Camera suggestions**. It is one switch for the whole show.

**Take it, or don’t**

When someone has been speaking for a moment, Produce names their scene. **Put in preview** gets it ready, and **Take** puts it on the programme.

![Produce. Under the monitors a line says that the pulpit mic is speaking and names the scene Pulpit, with a button, Put in preview. In the list of scenes Pulpit is marked Suggested.](/shots/live/camera-suggestion.webp)

With **Put each one in preview**, the scene goes into the preview by itself, and still never onto the programme. A volunteer, who has no preview, gets a button that takes the scene.

Live goes by the microphones’ levels alone. Don’t pair a microphone that two people share, or a choir’s.

## Draft a name strap

Choose a lower third and find **People**. Add each person’s name, the line under it and their microphone if they have one, then switch on **Draft names**.

Produce then offers the name of whoever is speaking, or whoever the current part of the order of service names. **Fill in** writes it on the strap. Putting the strap on is still up to you, and a strap that is on the programme is never rewritten.

![Produce. A line under the monitors says Marcus Lee, Reader, named in Scripture reading, with a button, Fill in.](/shots/live/name-draft.webp)

## Keep a person framed

Choose a wide camera and, under **Auto-framing**, switch on **Follow the person**. Live finds the person and crops the picture to keep them in it. **Shot** chooses how close: **Whole**, **Waist up** or **Head**.

A picture that is zoomed in is softer, so keep **Zooms in** modest. With nobody in the picture it eases back out. If someone walks past close to the camera, it may follow them for a few seconds.

## Hide faces

Choose the source and, under **Privacy**, switch on **Hide faces**. Large tiles cover the faces Live finds, wherever the source is shown, sent or recorded. When Live can’t look in time, it covers the whole picture.

![Set up, with the roaming camera chosen. Under Privacy, Hide faces is on and dimmed, Covers is set to Faces, and a note says that faces can be shown again once this source is off the programme.](/shots/live/hide-faces.webp)

**It can miss a face**

One that is far away, turned aside, half out of the picture or in the dark may not be found. If someone must not be shown, keep them out of the picture, or set **Covers** to **Whole picture**, which needs nothing to be found.

The picture comes a quarter of a second late. Give the source’s sound a sync offset of 250 ms.

## Explain a problem

Open **Health** in the toolbar and switch on **Explain problems**. Under each problem Live then says why, as far as it can measure, and what to try first. These are plain rules, not a model. When they can’t tell, Live says so.

## Ask an AI service of your own

This is optional, and only for problems Live can’t explain. In **Settings**, under **AI service**, choose **Claude** or **OpenAI or compatible**, and type the model’s name and your church’s key. A compatible server can be your own, such as Ollama on the same Mac.

An **Ask** button then appears under such a problem. It shows the whole question first, and nothing is sent until you press **Send**.

| | |
|---|---|
| **What is sent** | Measurements and kinds of equipment. No names, addresses, keys or files, and no picture or sound. |
| **Where it goes** | Only to the service you chose, which may charge your church’s account |
| **Where the key is** | In the Mac’s keychain |

The answer can be wrong, so check it before you act on it. Lumora has tested this with stand-in servers, not with a real account at either service.
