# Log a TV in with a phone

Nobody wants to type a password with a remote. The TV shows a code, and a phone does the rest.

This is the OAuth 2.0 device authorization grant, RFC 8628, so a library for it will work.

**Ask for a code**

The TV calls [Request a TV code](/watch/api/login/request-tv-code). It gets a `user_code` to show, a `device_code` to keep to itself, and the address of the page to open.

**Show it**

Show the code, and `verification_uri_complete` as a QR code. The code lasts ten minutes.

**Ask whether it was used**

Every `interval` seconds, call [Get a TV’s token](/watch/api/login/get-tv-token). Until someone logs in, it answers `400` and `authorization_pending`. That isn’t a failure: ask again. On `slow_down`, wait longer each time.

**Keep the token**

Once the person has logged in on the phone, the answer has an `access_token` and who they are. It is given once. Keep it in the TV’s secure storage; it lasts 180 days.

![A TV shows a QR code and, beside it, an address to open and a six-character code.](/shots/watch/androidtv-sign-in.webp)

## If it ends without a login

| `error` | What to do |
|---|---|
| `expired_token` | The code ran out. Offer to get a new one. |
| `access_denied` | The person said no. Go back to where they were. |
| `invalid_grant` | The code is unknown, or was used already. Start again. |

## Log out

[Log out](/watch/api/login/log-out) ends the token on the server too. Do that before you forget it on the TV.
