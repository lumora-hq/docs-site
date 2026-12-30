# Put a message on the TV

From a file on a computer to a message people can watch, in four calls and some waiting.

## Before you start

You need a token of someone who may both add and publish: an owner or an administrator. Otherwise a media manager does the first steps and a publisher the last.

## Do it

**Make a draft**

Send the title and whatever else you know to [Add a message](/watch/api/admin/create-message). Nobody can see it yet. Keep its `id`.

**Start the upload**

Work out the file’s SHA-256, then [start an upload](/watch/api/uploads/start-upload) that names the message in `media_item_id`. Uploads speak tus 1.0, so a tus client can do this and the next step for you.

**Send the file**

Send it [in pieces](/watch/api/uploads/send-upload-bytes). If the connection drops, [ask how much arrived](/watch/api/uploads/get-upload-offset) and go on from there. An upload that stops waits a day.

**Wait for the video**

The server checks the file and makes the versions the TVs play. [Read the message](/watch/api/admin/get-message-for-staff) until its `asset` is `ready`. If it says `failed`, `error` says why.

**Publish it**

[Publish it](/watch/api/admin/publish-message) now, or give a time in `published_at`.

![A message on Android TV: its title, date, speaker and passage, a button to resume, and its chapters below.](/shots/watch/androidtv-message.webp)

## Put more with it

- [Sermon pages](/watch/sermon-pages): the preacher’s pages, as a PDF to read on the TV.
- [Captions, chapters and a picture](/platform/ai), which the server can draft from the recording.

## If someone else is editing

A message has a `version`. Send the one you read as `expected_version`. If someone changed the message since, you get `409` and `version_moved`, and nothing is overwritten.
