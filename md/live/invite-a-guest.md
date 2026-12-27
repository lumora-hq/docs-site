# Invite a guest

Someone at home joins from a browser and appears in Live like a camera, with sound. You let them in first.

## Do it

**Add a guest source**

In **Set up › Sources**, add a source and choose **Guest**. Give its sound a channel in **Set up › Audio**, as for any source.

**Send the link**

In the source’s **Invite** section, make a **New link** and copy it into a message. The link lets one person in. Unused, it ends after a day.

**The guest joins**

They open the link in Chrome, Edge or Safari, choose a camera and a microphone, and join. Nothing is installed.

**Let them in**

In Produce they show as **Waiting**. Only you see them. Press **Let in**, and their picture and sound go where the source is used. **Turn away** ends it.

Their page tells them when they are in preview and when they are live. If their connection drops, they can come back with the same link for two minutes. At most two guests can be connected at once.

## Guests outside the building

On the church’s network nothing more is needed. For a guest at home, open **Settings › Guests** and set these:

| Setting | What to put there |
|---|---|
| Address in links | A name of the church’s own, such as `live.example-church.org` |
| Certificate | The certificate and private key for that name, as PEM files |
| Port | `7443`, unless you change it |
| TURN servers | Only for guests whose network blocks UDP: a relay the church runs itself, such as coturn |

Then forward the port on the church’s router to this Mac, for both TCP and UDP.

**Why a certificate**

Browsers let a page use the camera only over HTTPS. Without a certificate Live makes its own, and the guest’s browser warns about it. That will do for a try in the building, but not for a guest at home.

## What the guest doesn’t get

They don’t see or hear the programme. If they need to follow the service, let them watch the stream, with its delay, or call them.
