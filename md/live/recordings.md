# Use the recordings

Live leaves ordinary files. Beside each recording it can write a record of the service and its chapters, for your own tools to read.

![Live’s Recordings view: five services in a list, each with its length and state, and the chosen one’s picture, file and steps towards Watch at the right.](/shots/live/recordings.webp)

## Where they are

Recordings go to `Movies/Lumora Live` unless you choose another folder. They are MP4 files written in short pieces, so a power cut loses seconds and not the service.

If the show keeps an archive, each recording is moved after the service into a folder with the date and the service’s name:

```
2026-12-20 Sunday Morning/
  <recording>.mp4
  <recording>.service.json      what happened, for your tools
  <recording>.youtube.txt       chapters to paste into a YouTube description
  <recording>.chapters.json     chapters for a podcast
```

The two chapter files are there only if the show asks for them.

## The record of the service

`service.json` says what was recorded. Times are in milliseconds from the start of the recording.

| Field | What it is |
|---|---|
| `format` | Always `lumora-live-service/1`. Check it before you read the rest. |
| `title`, `detail` | The service’s name, and when it started, in words |
| `file_name`, `duration_ms`, `size_bytes` | The recording |
| `markers` | The marks made while recording |
| `rundown` | The order of service, as it was when the recording stopped |
| `parts` | The parts the service went through: `item_id`, `title` and `at_ms` |
| `chapters` | The chapters made from the marks: `title` and `at_ms` |

`parts` is empty when nobody followed the order of service.

## How marks become chapters

- Chapter marks and the sermon’s marks count. Notes don’t.
- The first chapter is always at the start.
- A chapter shorter than ten seconds gives way to the one after it.
- With no marks there are no chapters.

`chapters.json` follows the Podcasting 2.0 chapters format, version 1.2.0.
