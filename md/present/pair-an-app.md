# Pair an app

An app gets in once, when someone at the Mac says yes. After that it opens its own sessions, on the church’s network only.

## Before you start

In Present, open **Settings › Phones and tablets** and switch remote control on. It listens on port `47520`. If your app runs on the same Mac, also turn on **Let apps on this Mac connect** under Advanced.

![Present’s settings, at Phones and tablets: remote control is on, three devices are paired, and each has a role.](/shots/present/settings-devices.webp)

## Pair it

**With the QR code**

![Present shows a QR code to pair a device, with an eight-character code and the Mac’s address beside it.](/shots/present/pairing-code.webp)

**Read the QR code**

It holds the Mac’s addresses, its key fingerprint and a secret. The secret works once, for two minutes.

**Make a key and ask**

Make a P-256 key in the device’s secure storage. Connect with TLS 1.3, accept only the fingerprint from the code, and call [BeginPairing](/present/api/pairing/begin-pairing).

**Wait for the answer**

Someone at the Mac approves the device and picks its role. [AwaitPairing](/present/api/pairing/await-pairing) says `PENDING` after 25 seconds; call it again.

**By typing a code**

![The Lumora remote on an iPhone, with fields for the Mac’s address and the code.](/shots/present/pairing-manual.webp)
![The remote waits for approval and shows the verification number 847 316.](/shots/present/pairing-waiting.webp)

**Type the address and the code**

The code has eight characters. Capitals, spaces and dashes make no difference.

**Show the verification number**

Connect without a pinned key and show six digits made from the Mac’s fingerprint. The Mac shows them too.

**Compare, then approve**

If both numbers match, someone approves the device. Only then keep the fingerprint.

![Present asks whether to let Sam’s iPhone pair: it shows a six-digit number to compare, the role it will get, and Decline and Approve.](/shots/present/pairing-request.webp)

## What the QR code says

```
lumora://pair?v=1&id=<desktop id>&name=<name>&addr=<host:port>,<host:port>&fp=<fingerprint>&secret=<secret>
```

Values are percent-encoded. There may be several addresses, so try them in order.

## Check the key

The certificate is self-signed, so don’t check its chain or its name. Check its key instead. The **fingerprint** is the SHA-256 of the certificate’s SubjectPublicKeyInfo, in lowercase hex.

The **verification number** is the fingerprint’s first four bytes, read as a big-endian number, modulo 1,000,000. Write it as six digits, with zeros in front.

## Open a session

Ask for a challenge with [GetChallenge](/present/api/sessions/get-challenge), sign it with the device’s key, and send it to [OpenSession](/present/api/sessions/open-session). Calls after that carry the token you get back:

```
authorization: Lumora-Session <token>
```

The token lasts 30 minutes, so [renew it](/present/api/sessions/renew-session) well before.

**A session belongs to its connection**

If the connection drops, open a new session on the new one. A token sent over another connection is refused with `no-session`.

## When the Mac’s key changes

Present can replace its key without pairing again. While it does, each session carries `next_fingerprint`. Keep it beside the one you have and accept either. The first time the Mac shows the new key, keep that one and forget the old.

## When it is refused

| Reason | What it means |
|---|---|
| `pairing-expired` | The code was used, or its two minutes are over. Make a new one. |
| `pairing-declined` | Someone at the Mac said no. |
| `remote-disabled` | Remote control is switched off in Present. |
| `rate-limited` | Too many attempts. Wait a minute and try again. |
