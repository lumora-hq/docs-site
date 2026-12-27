# Make a church’s own app

Each church gets its own TV app, with its own name, icon and colours. One folder makes it.

The apps have no list of churches to pick from. A build is one church’s app, and a folder under `churches/` holds everything that makes it theirs.

![The live guide in a church’s own TV app, with a row for each campus and the church’s mark and name at the top left.](/shots/watch/tvos-live-guide.webp)

## What is in the folder

| File | What it holds |
|---|---|
| `church.json` | The church’s name, colour, time zone, the address people log in at, and its server |
| `church.xcconfig` | The Apple TV app’s name and bundle identifier |
| `Church.xcassets` | The church’s mark, and the icons made from it |

## Do it

**Copy the sample**

Copy `churches/harbor-light` to a folder with the church’s id as its name.

**Fill in church.json**

```json
{
  "id": "harbor-light",
  "name": "Harbor Light Church",
  "short_name": "Harbor Light",
  "lockup": ["Harbor Light", "Church"],
  "brand_color": "#1b2a4a",
  "domain": "harborlight.example",
  "sign_in_url": "harborlight.example/tv",
  "time_zone": "America/New_York",
  "server": "https://watch.harborlight.example"
}
```

`id` is the same id the API uses. If `server` is `null`, the app shows a sample catalogue instead, which is handy for looking at the colours.

**Put in the church’s mark**

Replace the mark in `Church.xcassets`. The apps draw it on `brand_color`.

**Build it**

For Android TV, Google TV and Fire TV, name the folder when you build:

```bash
./gradlew :app:installDebug -Pchurch=harbor-light
```

The other apps say how in their own `README.md`.
