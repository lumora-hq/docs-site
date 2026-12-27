# The guest link

The page behind an invitation speaks WHIP, so other software can join as a guest too. These are its requests.

A link looks like this. The code is 22 characters, and Live serves everything under it itself:

```
https://live.example-church.org:7443/g/<code>
```

## Join

Send an SDP offer, as [WHIP](https://www.rfc-editor.org/rfc/rfc9725) says. Gather your ICE candidates first: Live doesn’t take them later.

```http
POST /g/<code>/whip HTTP/1.1
Content-Type: application/sdp
Lumora-Guest-Name: Mike%20Jones

v=0
…
```

```http
HTTP/1.1 201 Created
Content-Type: application/sdp
Location: /g/<code>/whip/<resource>
Lumora-Seat-Key: <seat key>

v=0
…
```

| Header | What it is |
|---|---|
| `Lumora-Guest-Name` | The name the operator sees, percent-encoded. At most 60 characters are kept. |
| `Lumora-Seat-Key` | Proves that you hold the seat. Send it with every later request. |
| `Location` | What to `DELETE` when you leave. |

The offer needs one H.264 picture, with packetization mode 1, and one Opus sound. Live asks for at most 1080p and 4 Mbps. An offer may be 64 KB.

## Wait to be let in

Ask now and then, with the seat key:

```http
GET /g/<code>/state HTTP/1.1
Lumora-Seat-Key: <seat key>
```

```json
{ "state": "waiting", "tally": { "program": false, "preview": false } }
```

| `state` | What it means |
|---|---|
| `open` | Nobody has joined with this link yet. |
| `waiting` | The operator sees you. Nobody else does. |
| `admitted` | You are in. `tally` says when you are in preview and when you are live. |
| `lost` | Your connection dropped. |
| `taken` | Someone else holds the seat. |
| `ended` | It is over. The answer is a `410`, with a `message` to show. |

## Come back after a drop

Send a new offer with the seat key within two minutes. If you were let in before, you don’t have to be let in again; if you were still waiting, you wait again. You get a new seat key and a new `Location`.

## Find the relay

```http
GET /g/<code>/config HTTP/1.1
```

The answer has the show’s `title`, the source’s name, and `ice_servers` in the form a browser’s `RTCPeerConnection` takes. Credentials for a relay last six hours. If `relay_only` is true, send only through the relay.

## Leave

```http
DELETE /g/<code>/whip/<resource> HTTP/1.1
```

You can still come back within two minutes. After that, a link whose guest had been let in is spent.

## When it is refused

| Status | Why |
|---|---|
| `400` | The offer can’t be read. |
| `403` | Someone else holds the seat, or the request came from another site’s page. |
| `404` | There is no such link. |
| `410` | The link has ended or run out. |
| `415` | The offer wasn’t sent as `application/sdp`. |
| `422` | No H.264 or no Opus, or more than one picture or sound. |
| `429` | More than five wrong codes from your address in ten minutes. `Retry-After` says how long to wait. |
| `503` | Two guests are connected already. |

**Not from another website**

Live refuses requests that carry another site’s `Origin`. A page of your own can’t join; an app can.
