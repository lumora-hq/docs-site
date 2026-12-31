# How editing together works

The protocol by which devices edit one Teach notebook together, how it is encrypted, and what it does not protect against.

With “Edit Together”, a few people write in one notebook, each on their own iPad, iPhone or Mac, on the same Wi-Fi. This page is the whole of how the devices find each other, agree on keys and encrypt what they send. It is version 1 of the protocol, and anyone may read it and check it.

**Nobody outside Lumora has reviewed it yet.** If you find a fault, please [tell us](https://lumorahq.xyz/support.html).

The algorithms are standard ones. The handshake follows the XX pattern of the [Noise Protocol Framework](https://noiseprotocol.org/noise.html), with two additions that are described below.

## Who connects to whom

One person's device is the **owner's**: it shares the notebook and is the hub. Every other device, a **guest's**, has one TCP
connection to it. There is no server and no account. Only Apple's CryptoKit is used: X25519, HKDF and HMAC with SHA-256,
SHA-256, and ChaCha20-Poly1305. It was chosen over the TLS of the Network framework because TLS would need certificates, which the
system offers no way to make, and gives no digits that both sides are bound to before they see them.

For each notebook, each device makes a lasting X25519 key, kept in the Keychain (`AfterFirstUnlockThisDeviceOnly`, never synced).
It is made for that notebook alone, so it does not show that two notebooks are used by one device. A person's id is the first 16
bytes of SHA-256 over `"Lumora Teach person"` and their public key, so nobody can take another's id.

## Finding

Nothing is advertised, listened for or connected to until someone shares, joins, or opens a notebook that is shared or joined.

The owner's device advertises `_lumora-teach._tcp` with an instance name of eight random hexadecimal digits, and a TXT record:

| Key | Value |
| --- | --- |
| `v` | The protocol's version |
| `s` | A random salt of 16 bytes, new for every advert. The host name and the port may stay the same, and show that two are one device's |
| `c` | The first 8 bytes of HMAC-SHA256 with the salt as key over `"code"` and the six digits. Left out while no new people are taken |
| `r` | The same over `"share"` and the 32-byte share secret, which only people who were let in have. They find the notebook by it |

**The code is not a secret.** Anyone on the network can try all million against `c`. It says which notebook is meant, and lets a person
knock.

The owner's device listens at a port from 20000 to 49151 that it chooses by chance. It does not leave the choice to the system: macOS then gives
ports that connections had a moment ago, and a listener there may refuse everyone while it says that it is ready.

A link is `lumorateach://join?c=<code>&k=<owner's public key>&p=<port>&h=<address>…`. The key makes it a stronger way in than the
code, if it came from the right person: a link from a stranger, or on a web page, has the stranger's key and leads to them, so Teach
must say what it is about to do and ask. A link is followed only to numeric addresses in the private ranges (10/8, 172.16/12, 192.168/16, 169.254/16, fc00::/7) and ports from 1024.

## Agreeing on keys

The handshake is that of Noise XX, with two seals (commitments) added so that the four digits cannot be steered.
`J` is the guest, `O` the owner. `eJ`, `eO` are one-time keys, `sJ`, `sO` the lasting ones, `n` 32 random bytes.

```
J → O  hello    "LTeT", lowest version, highest version, SHA256("joiner" ‖ eJ)
O → J  answer   version, eO, SHA256("owner" ‖ n)
J → O  opening  eJ, enc(sJ), enc()
O → J  proof    n, enc(sO), enc()
```

As in Noise, both keep a running hash `h` and a chaining key `ck`. They begin as SHA-256 of
`"Lumora Teach together 1, X25519 ChaChaPoly SHA256"`. `mix(x)` sets `h = SHA256(h ‖ x)`. A shared secret `z` gives
`ck ‖ k = HKDF(ikm: z, salt: ck, info: "key", 64 bytes)` and starts the count of nonces at 0. `enc(x)` is ChaCha20-Poly1305 under `k` with `h` as
associated data; its output is mixed into `h`. A nonce is four zero bytes and then the count, 8 bytes, little-endian. The order is:

1. mix `hello`; mix `answer`; mix `eJ`; secret `eJ·eO`; `enc(sJ)`; secret `sJ·eO`; `enc()`.
2. mix `n`; `enc(sO)`; secret `eJ·sO`; `enc()`.
3. The keys of the connection are `HKDF(ikm: ck, salt: h, info: "connection", 64 bytes)`: first the guest's to send with, then the owner's.

Each side checks the other's seal when it is opened. A shared secret of zeros is refused. If a guest knows which owner to expect,
from a link or from before, any other `sO` ends the handshake. An owner that speaks none of the versions answers with 65 zeros; both
version bytes are in `h`, so nobody can change them unseen.

### The four digits

`HKDF(ikm: eJ·eO, salt: SHA256(hello ‖ answer ‖ eJ ‖ n), info: "check", 8 bytes)`, as a number, modulo 10 000.

Someone in between has to finish one handshake with each side, and wants both to show the same digits.

- Towards the guest they must choose `eO` and seal `n` when they have seen only a seal over `eJ`. After that nothing is left to choose.
- Towards the owner they must seal `eJ` before they see `eO`. They learn the digits only when the owner sends `n`.
- The lasting keys are chosen later, so they are not in the digits. They need not be: they are proven inside the channel that the digits
  vouch for.

So each finished handshake is one guess, right one time in ten thousand. What is left is to go on guessing: to finish handshakes on both
sides, drop those that do not fit, and keep the pair that does. The number of guesses is therefore counted **before** the other side can
work the digits out, and whether or not a knock is ever seen:

- **The owner's device** takes one of 8 places before it sends `n` to a key it does not know. The place is given back when the owner answers. If the
  other side leaves in any other way, that counts as withdrawn, and after 4 of those in ten minutes there are no places. A handshake
  without a place is finished, so that a reason can be given, but it can never become a knock.
- **A guest who has only a code** sends `eJ` to at most 3 devices in one try to join, whoever answers. Then the join ends, and says to ask for
  the link. With a link, or coming back, the owner's key is known and must fit, so there is no such limit.
- A guest takes no `welcome` that comes before `wait`, unless it knows the owner's key: nobody comes in for the first time without digits.

At most 3 on one side meet at most about 12 on the other: a chance of about 36 in 10 000, or 1 in 280, for someone who controls the network
through a whole try and is not noticed. Each further try by the guest gives them about as much again, as the owner's places allow. The link has no such chance, and is the better way
where that matters.

**The digits protect only if both people look at them.** The owner lets someone in; the guest has nothing to confirm. A guest who
does not compare can be led to a stranger's notebook.

## The connection

A message is one or more frames: 4 bytes of length, big-endian, then ChaCha20-Poly1305 over one byte (1 for the message's last piece, else 0)
and up to 256 KiB. The length is the associated data; the nonce counts frames, for each direction, in the same way as above. A frame that was changed, repeated, left out or
moved does not open, and the connection is closed. A connection that is cut looks like a network that failed, and is treated so.

Each device says something at least every 4 seconds; after 14 of silence the connection is closed.

## At the door

The guest sends `hello` (name, code if it is new, format version). The owner's device then:

1. refuses another format version;
2. refuses a key that was removed (`removed`), and one that was let in before the owner stopped and shared again (`ended`, the last 500). Neither
   takes a place among the guesses. With the new code or link such a person's device makes a new key and knocks like anyone;
3. lets in a key that was let in before, without asking;
4. refuses a hello with no code (`ended`) or a wrong one (`notFound`);
5. says `wait` and asks its person, who sees the name and the digits.

`welcome` has the notebook's id, the share secret, the people and the owner's addresses. Before it a message may be 32 KiB, after it 16 MiB.

The owner chooses the notebook's id, so a guest refuses one that it shares itself, or that it edits with an owner who has another key. It keeps a record only when
the app says that the notebook was taken in. **The app must ask before it joins what came to a notebook it has already**: from then on
everything in that notebook, private notes and recordings aside, goes to the owner.

Removing someone closes their connection, forgets them and keeps their key in a list of those who are refused (the last 500). Their device deletes its record.
They can knock again with a new key and are let in only by a person. So can someone who may only view: leaving and knocking again, they are let in to edit, if the owner lets them in. The share secret does not change: it is good for finding, never for coming in.

## Changes

Both say what they have: `have`, a SHA-256 for each page. Each then sends what the other lacks, and from then on only what is new:
a part of the notebook in the format's own files, with only the pages, strokes and objects that changed. A part is joined in
by the format's merge, which adds and never takes absence for erasing. After a cut connection the same happens again.
The owner's device passes on what guests send. Who a change is by is taken from the connection, not from what the message says.

Pictures and PDFs are asked for by name, in pieces of 256 KiB. The name is the SHA-256 of the content; it is checked, and so are the first bytes for the kind of
file. Until it is there the page is given to the app, and passed on, without that picture.

**Never sent:** `notes.json`; and any file whose name is not 64 hexadecimal digits and `.png`, `.jpg` or `.pdf`, or that no page shows. So a recording
or a transcript cannot be asked for. `notes.json` in a part that arrives is not read.

**Refused by the owner's device:** any change and any notice from someone who may only view.
A guest's record keeps what they may do, so their own app holds to it too while the owner is out of reach.

## What is limited

These are what the owner's device takes. A guest's takes five times as many pages, erased pages and pictures, for the owner's own work is not limited.

Connections that were not let in (24), the time they have (10 seconds, five minutes at the door), people (24), guesses at the digits, the size and rate of messages, full
exchanges, pages, strokes and their points, objects, texts, the whole notebook (about 400 MiB), pictures (256 MiB each, 2 GiB in one session), and the numbers a page is drawn from. A stroke or object outside
the limits is left out and the rest is taken. The limits are checked after the JSON is read, so the size of a message bounds the work of reading it. What cannot be read ends the connection.

## What it does not protect against

- **People who were let in.** Someone who may edit can erase everything; revisions are for that. Someone who may view has a copy
  and can keep it, and so has someone who was removed. They can also hand it on.
  Someone who may edit can also keep the others' devices busy, or fill the notebook up to its limits, until they are removed.
  What they put in stays, as anyone's work does. Each person may add 5 000 erased pages while the notebook is open, so that they cannot fill the
  list (200 000) and keep others from erasing any, and may have 500 pictures waited for at a time.
- **Digits nobody compares**, and the chance of a guess, as said above.
- **Being seen.** Anyone on the network can see that a device shares a notebook, who connects to it, when and how much. The host name
  that Bonjour gives (`Someones-iPad.local`) is the system's, and often has a name in it. Teach cannot change that.
- **Being disturbed.** Someone on the network can cut connections, knock until the door is closed for a while, or
  advertise the same code. By that they learn the name that a guest gives, and may bring them to their own notebook if the digits are not compared.
- **A device in the wrong hands.** The keys are as safe as the Keychain, and the notebook as the device.
- **Calls to other devices of the owner's choosing.** The owner says at which addresses it is found. A guest's device calls them while it looks for the owner:
  private addresses only, ports from 1024, at most four and the one where the owner was, and after five rounds only that one.
- **A Keychain that keeps nothing.** If it cannot be written down that someone was taken out or may only view, the record is removed: after the app
  starts again the notebook is not shared, and nobody comes back by an old record.
- **Faults in the system's readers of pictures and PDFs**, which read what people who were let in send.
- **Keys taken later:** one-time keys protect what was said before a lasting key was stolen. They do not protect what is said after.
- **Clocks.** The later change wins by the devices' own clocks, as in every merge of this format.
