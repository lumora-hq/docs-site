# How to show song lyrics on your church livestream

Put the words of the songs and the readings over the camera, so that people at home can sing along. The room’s own slides stay as they are.

**Live and Present haven’t been released yet**

There is nothing to download so far, and this hasn’t been used in a real service. This guide shows how it works today. Rehearse it with your own Macs first.

## What you’ll have at the end

- **During a song.** The words along the bottom, over the camera
- **During a reading.** The verse, over the camera too
- **The rest of the time.** The camera alone

## What you need

| | |
|---|---|
| **Lumora Present** | On the Mac that runs the slides. |
| **Lumora Live** | On the Mac that runs the stream, with your camera already in it. |
| **NDI Tools** | A free download from the makers of NDI, for each of the two Macs. It carries the words from one app to the other. |
| **One network** | Both Macs on the same one, with a cable if you can. |

Neither app can use NDI in its App Store version.

## Step by step

**Install NDI Tools**

Install it on both Macs. Then quit both apps and open them again. In Present, **Settings › Screens and sound** now says that NDI is installed, beside **Outputs**.

**Send the words from Present**

In **Settings › Screens and sound**, press **Add an output…**. For **Send to**, choose **A network video source (NDI)**. The rest is then set for you: it shows **Broadcast**, and the background is **Transparent**. Keep the name, such as Lumora – Broadcast, and press **Add output**.

Then open **More** on the new output’s card. For **Songs and readings look**, choose **Lower Third**. The stream now gets two lines along the bottom, while the room keeps its full slides.

**Take them in Live**

In **Set up › Sources**, press **Add a source…**. Open **Picture from** and, under **NDI**, pick the name from the last step. Change the **Name** to something short like Stream words, and press **Add source**.

While Present shows a slide, its words are in the source’s picture. They are on black there. In a scene, the camera shows behind them.

![Live’s Set up view: seven sources with their pictures, among them Lumora Present, and the chosen source’s settings at the right.](/shots/live/setup.webp)

**Make a scene with both**

In **Set up › Scenes**, press **Add a scene…**. For **Shows**, choose your camera, call the scene something like Band and lyrics, and press **Add scene**.

Then go to **Layers** at the right. Use **Add a layer** to put in Stream words. If Present is sending, Live lays it over the whole picture. If its place says anything else, change it to **Full frame**. It has to be above the camera in the list: the top is drawn in front. Keep a scene with the camera alone too.

**If you started with Two cameras and lyrics**

That show has the scene already: **Wide + lyrics**. In **Set up › Sources**, open its source **Lyrics** and, for **Picture**, pick Present’s NDI output. Live then says that the words may be cut off, because the scene is made for full slides. Press **Show at full frame**.

**Use it in the service**

In Present, open the service and press **Present this service**, then **Start presentation**. In Live, go to **Produce** and choose the scene. Look at it in **Preview**, then press **Take**. From here on the person at Present changes the words, in the room and on the stream at once. You only choose the scene.

![Live’s Produce view during a service: Preview at the left with a slide from Present, Program at the right with the pulpit, and the scenes below them, one of them Band and lyrics.](/shots/live/produce.webp)

## Before you go live

- [ ] You have gone through every verse of one song, and the stream kept up
- [ ] The words can be read on a phone
- [ ] They don’t cover anyone’s face
- [ ] You have cleared the slide in Present, and only the camera was left
- [ ] Your church’s licence covers showing the words online, not only in the room

## If something is wrong

**Live doesn’t list Present’s output**

Check that NDI Tools is on both Macs, that Present was opened again after you installed it, and that both Macs are on the same network. In System Settings › Privacy & Security › Local Network, both apps have to be allowed.

**The camera is there, but no words**

Look at the source in **Set up › Sources**. If the words are in its picture, the layer is in the wrong place: set it to **Full frame** in the scene. If they aren’t, check that a slide is live in Present and isn’t cleared.

**There is a colour or black behind the words**

In Present, open the output’s settings and set **Background** to **Transparent**.

**The words fill the whole picture**

The output has the same look as the room. Under **More** on its card, set **Songs and readings look** to **Lower Third**.

**The camera covers the words**

In the scene, the camera is above the words. Move Stream words to the top of the list of layers.

**The words are on the stream when they shouldn’t be**

Take the scene that has the camera alone, or clear the slide in Present. Clearing it takes the words off the room’s screen too.

## What to do next

- [Follow the order of service](/live/follow-present#follow-the-order-of-service). Live keeps up with Present’s plan, and marks the chapters.
- [Stream to your own server](/live/stream-to-your-own-server). So that people can watch in your church’s own TV app.
- [Move your songs over](/present/move-your-songs). From ProPresenter, EasyWorship and others.
