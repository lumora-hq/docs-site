# Build on Display

Display shows welcomes, notices and live slides on the church’s screens. Its API does everything the console does, so your own script can too.

## What you can do with it

- Make layouts and playlists, and publish them to groups of screens.
- See which screens are well, and what each one shows.
- Put a message up in seconds, and take it down again.
- Tell the screens what is on in a service.
- Write a player of your own, for a screen that the others don’t run on.

![The Screens page in the Mac app: the groups Lobby, Hallways and Overflow room with a small picture of each screen, and beside them the details of the screen Front doors.](/shots/display/screens.webp)

## Where it runs

One server holds the church’s content and gives it to the screens. It runs on a machine of the church’s own: inside Lumora Display on a Mac, or as a program by itself. Everything is on one port, which is `8490` unless someone changed it:

| Address | What is there |
|---|---|
| `/` | The web console |
| `/kiosk/` | A player for a web browser |
| `/lumora.display.v1.…` | The API, as gRPC and gRPC-Web |
| `/assets` | [Pictures and videos](/display/upload), by plain HTTP |
| `/healthz` | `{"status":"ok"}` while the server is well |

At first it listens only on its own machine, at `127.0.0.1`. The server does no TLS itself. On anything but a network you trust, put it behind a proxy that does, and tell it its address with `--public-url https://display.harborlight.example`. The proxy must pass HTTP/2 and `Host` through, and must not hold back streamed replies.

## Make your first call

You need [grpcurl](https://github.com/fullstorydev/grpcurl) and the `.proto` files, in a folder called `proto`.

**Ask whether it is there**

Anyone may ask this. It says which version runs and whether the church has been set up.

```bash
grpcurl -plaintext -import-path proto -proto lumora/display/v1/admin.proto \
  127.0.0.1:8490 lumora.display.v1.AccountService/GetStatus
```

**Log in**

A log-in is a cookie. With `-v`, grpcurl prints it among the reply’s headers, and this keeps it:

```bash
SESSION=$(grpcurl -v -plaintext -import-path proto -proto lumora/display/v1/admin.proto \
  -d '{"email": "sam@harborlight.example", "password": "<your password>"}' \
  127.0.0.1:8490 lumora.display.v1.AccountService/LogIn |
  sed -n 's/^set-cookie: lumora_display=\([^;]*\).*/\1/p')
```

**List the screens**

Send the cookie, and `origin` with the server’s own address. Both are needed on every call for staff.

```bash
grpcurl -plaintext -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  127.0.0.1:8490 lumora.display.v1.FleetService/ListDevices
```

Behind https, leave out `-plaintext`, use the public address in both places, and call the cookie `__Host-lumora_display`.

**Why origin?**

It keeps other websites from using a person’s log-in. So a web page at another address can’t call the API, but a script or an app can.

## Give your script an account

A log-in holds for 14 days. Give a script an account of its own, with the lowest role that does the job, so that you can end it without locking a person out. [InvitePerson](/display/api/people/invite-person) makes the account, and [UseCode](/display/api/account/use-code) sets its password and logs in.

| Role | May |
|---|---|
| Viewer | See everything, change nothing |
| Editor | Change content and schedules, publish, put up messages |
| Administrator | Also look after screens, groups and people, and put up emergency messages |

Each call’s page says who may call it. Screens don’t have a role: a player [proves who it is with its own key](/display/write-a-player).

## How things are saved

- **Saving changes nothing on a screen.** [Publishing](/display/publish) does. A [message](/display/messages) needs no publishing: it goes up at once.
- **A save replaces the whole thing.** Send all of its fields, not only the ones you changed.
- **`revision` guards against overwriting.** Send the one you read. If someone changed the thing since, you get `ABORTED` and nothing is lost.
- **What is in use can’t be deleted.** The refusal names what uses it.

## How answers are written

These pages write field names as the contract does, as in `group_id`. grpcurl takes them like that and prints them as `groupId`. Fields that are empty, zero or false are left out. Whole numbers of 64 bits, such as `revision` and `size_bytes`, are text in JSON. Bytes are base64, and times are UTC, as in `2027-01-03T15:10:00Z`. Ignore fields that you don’t know.
