# Stream from another encoder

Any encoder that speaks RTMPS, RTMP or SRT can stream to the church’s server. This is how it says who it is, and which service it is for.

## Where to send it

The stream key takes the place of a login. Beside it you can name the service, by its id:

| Protocol | Address | The key and the service |
|---|---|---|
| RTMPS | `rtmps://<server>:<port>/live` | stream name `<key>?event=<service>` |
| RTMP | `rtmp://<server>:<port>/live` | stream name `<key>?event=<service>` |
| SRT | `srt://<server>:<port>`, as the caller | stream id `#!::r=<key>,m=publish,event=<service>` |

A server listens on port `1935` for RTMP and `9710` for SRT unless it was set up differently. RTMPS is on whichever port the server’s owner gave it.

With ffmpeg:

```bash
ffmpeg -re -i service.mp4 -c:v libx264 -g 60 -c:a aac -f flv \
  "rtmps://watch.harborlight.example:1936/live/$KEY?event=christmas-eve"
```

**Use RTMPS over the internet**

RTMP and SRT send the key in a form that others on the way could read.

## What it must send

- **Picture:** H.264, at most 3840 × 2160 unless the server allows more, with a key frame in the first ten seconds. A key frame every two seconds is best.
- **Sound:** AAC, or none.

The server doesn’t make smaller versions while the service is on, so send what viewers’ connections can take.

## Which service gets it

- **You name one.** It goes there or is refused. It never goes to another. The service must be on now, start within two hours, or have started in the last twelve.
- **You name none.** It goes to the service nearest now. If there is none, it is recorded and waits for one.

[ListLiveEvents](/live/api/session/list-live-events) gives the ids, with `accepts_stream` for each.

## If the connection drops

Connect again with the same key and service within 30 seconds, and viewers stay on the same stream. The recording goes on in the same file. After that the service ends, and what was recorded is made into a message.

## When it is refused

Over SRT the caller gets a rejection code; `1404` means the named service can’t take the stream. Over RTMP it is `NetStream.Publish.Rejected`, with the reason in words. The usual ones are a revoked key, a service that was cancelled, and a service that someone else is streaming to.
