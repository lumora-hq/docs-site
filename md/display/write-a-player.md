# Write a player

How a program becomes one of the church’s screens, what it is given, and the rules that keep a screen right without a network.

## Become a screen

**Make a key**

An Ed25519 key pair. The private half never leaves the device. It is the screen’s identity.

**Show the code**

Send the public half, 32 bytes, to [BeginEnrollment](/display/api/enrollment/begin-enrollment). Show the `code` you get, large. It lasts ten minutes.

**Wait for a yes**

Sign the `challenge` and call [GetEnrollment](/display/api/enrollment/get-enrollment) with it every three seconds. If someone says no, or the time runs out, begin again with a new code.

**Keep what you get**

Once approved, write down `device_id`, `tenant_id` and `signing_keys`. You need them for as long as this is the church’s screen.

## Sign with a context

What you sign is never the bytes alone. It is a context in ASCII, one zero byte, and then the bytes. A signature made for one purpose is then no good for another.

```javascript
const signature = async (key, context, bytes) => {
  const name = new TextEncoder().encode(`lumora.display.v1.${context}`);
  const all = new Uint8Array(name.length + 1 + bytes.length);
  all.set(name);
  all.set(bytes, name.length + 1);
  return new Uint8Array(await crypto.subtle.sign("Ed25519", key, all));
};
```

| Context | Signed by | Over |
|---|---|---|
| `lumora.display.v1.enroll` | The player | The challenge from BeginEnrollment |
| `lumora.display.v1.session` | The player | The challenge from GetChallenge |
| `lumora.display.v1.manifest` | The server | A `Manifest` |
| `lumora.display.v1.overrides` | The server | An `OverrideSet` |
| `lumora.display.v1.service` | The server | A `DeviceService` |
| `lumora.display.v1.keys` | The server | A `SigningKeySet` |

## Open a session

Get a challenge from [GetChallenge](/display/api/enrollment/get-challenge), which is good once and for a minute. Sign it and call [OpenSession](/display/api/enrollment/open-session). Then send the token with every call and every file:

```http
authorization: Bearer <token>
```

It lasts 15 minutes. Open another before it ends. If a call says `UNAUTHENTICATED`, open a new session and try that call once more.

The reply also has the server’s time. Work out how far your clock is off, keep that, and go by the server’s clock from then on.

## Keep in touch

**Listen**

Open [WatchDevice](/display/api/display/watch-device) and keep it open. It begins by saying where things stand. Then something comes at least every 15 seconds. After 45 seconds of silence, open it again.

**Fetch what is new**

When `latest_revision` isn’t what you have, call [GetManifest](/display/api/display/get-manifest). It names everything the screen needs.

**Get the files**

Fetch each asset you don’t have from `/assets/<sha256>`, with your token. Check its SHA-256 before you use it.

**Change over**

When everything is there, wait for `activate_at` if there is one, then change in one step. If power is lost before that, the old content must still be whole, and after it the new.

**Report**

Call [ReportPlayback](/display/api/display/report-playback) every 15 to 30 seconds, and soon after a change. The console believes that a screen shows something only when the screen says so.

If the server can’t be reached, go on playing. Try again after a second, then wait longer each time, up to a minute. Add some chance to the wait, so that all the screens don’t come back at once.

## Check what is signed

Everything you play comes as a `Signed`. Before you use it:

1. Find the key named by `key_id` among those you trust. If it isn’t there, refuse it.
2. Check the signature over the context and the `payload`, exactly as the bytes came.
3. Only then decode it.
4. Check that `device_id` and `tenant_id` are your own.
5. Refuse one whose `sequence` is lower than the last you took. For a `DeviceService`, refuse the same number too.

Keep the bytes as they came, and check them again when you start.

If [OpenSession](/display/api/enrollment/open-session) brings `signing_keys`, check that set with a key you already trust. If its `sequence` is higher than your last, take its keys in place of yours.

## What is inside

These are the messages in a `payload`. The API’s own pages describe the types they are made of.

```proto
message Manifest {
  string revision = 1;       // a name, and no more than that
  string tenant_id = 2;
  string device_id = 3;
  ScreenGroup group = 4;     // time zone, usual playlist, rules for a service
  google.protobuf.Timestamp issued_at = 5;
  google.protobuf.Timestamp activate_at = 6; // absent: as soon as it is ready
  string min_client_version = 7;
  Brand brand = 8;
  repeated Layout layouts = 9;
  repeated Playlist playlists = 10;
  repeated Schedule schedules = 11;
  repeated ManifestAsset assets = 12;
  uint64 sequence = 13;
}

message ManifestAsset {
  string asset_id = 1;       // what layouts call it
  string sha256 = 2;
  string mime = 3;
  uint64 size_bytes = 4;
}

message OverrideSet {
  string tenant_id = 1;
  string device_id = 2;
  uint64 sequence = 3;
  google.protobuf.Timestamp issued_at = 4;
  repeated Override overrides = 5; // all that hold, in place of the last set
}

message DeviceService {
  string tenant_id = 1;
  string device_id = 2;
  uint64 sequence = 3;
  google.protobuf.Timestamp issued_at = 4;
  google.protobuf.Timestamp expires_at = 5; // from then on there is no service
  ServiceState state = 6;    // absent: no service
  google.protobuf.Timestamp phase_since = 7;
  google.protobuf.Timestamp item_since = 8;
}

message SigningKeySet {
  uint64 sequence = 1;
  repeated SigningKey keys = 2;
}
```

[Schedules](/display/schedules) says what plays when. Keep an `OverrideSet` on disk, so that a message is still there after a restart. Never write down a `DeviceService`: after a restart, wait to be told again.

## Do what you are asked

A command comes over the stream. Do each `id` once, and never after `expires_at`. Say what came of it with [ReportCommand](/display/api/display/report-command). If you must restart to do it, report `COMMAND_RESULT_ACCEPTED` first and `COMMAND_RESULT_APPLIED` when you are back.

## When you are removed

**Clear the screen for one reason only**

A removed screen gets `PERMISSION_DENIED` with the metadata `lumora-reason: device-revoked`. Then delete the content, the keys and your own key, and show a new code. Any other refusal may come from a proxy on the way. Go on playing.
