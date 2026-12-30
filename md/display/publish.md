# Make and publish

Layouts go into playlists, and playlists go to groups of screens. Nothing changes on a screen until you publish.

## The pieces

| Piece | What it is |
|---|---|
| Asset | A picture or a video that was [uploaded](/display/upload) |
| Layout | One picture on a screen: words, pictures, a clock, a QR code, a countdown |
| Playlist | Layouts that follow each other, each for its own time |
| Group | Screens that show the same, with a usual playlist |
| [Schedule](/display/schedules) | A playlist that plays on some groups at certain times |

![The layout editor in the Mac app, with a picture of a lighthouse at sunset, the words Picnic by the harbor and Saturday at noon, on the green, and a QR code. The parts are listed on the left and the settings of the chosen text are on the right.](/shots/display/editor.webp)

## In the Mac app

**Make a layout**

Under **Layouts**, start from a template or an empty one. Put in parts with **Add**, and move them with the pointer. **Look again**, at the left, says what may be hard to read. Save it with **⌘S**.

**Put it in a playlist**

Under **Playlists**, and choose how long each layout stays.

**Give the playlist to a group**

Under **Screens**, open a group’s settings and make it the **Usual playlist**. That needs an administrator. Or let a [schedule](/display/schedules) play it.

**Publish**

Press **Publish** at the top, tick the groups, and choose **Now** or **At a time**. **Before it goes** says what is missing.

If something is wrong after all, **Go Back to This…** beside an earlier one puts it on the screens again.

## In a script

**Save a layout**

[SaveLayout](/display/api/content/save-layout) takes a list of parts. The first is the furthest back. Each has a place on a grid of 48 columns by 27 rows, counted from 0. An upright screen has 27 by 48, and if you give no place for it, one is worked out.

Colours are the church’s own, by name, so a layout follows when the brand changes.

**Put it in a playlist**

[SavePlaylist](/display/api/content/save-playlist) takes layouts in order, each with a time in milliseconds and a way to come on: a cut or a fade.

**Give the playlist to a group**

Make it the group’s usual one with [SaveGroup](/display/api/fleet/save-group), which needs an administrator, or let a [schedule](/display/schedules) play it.

**Check, then publish**

Call [PublishLayout](/display/api/display/publish-layout) with `validate_only` to see what is wrong. Then call it again without, and with a new UUID in `request_id`. It takes everything the groups use, as one revision that never changes.

**See it arrive**

[ListPublications](/display/api/scheduling/list-publications) says how many screens have it and how many show it. The state is `ROLLOUT_STATE_COMPLETE` once every screen has said so itself.

![The Publish page in the Mac app: four groups to publish to, now or at a time, and a note. Beside it, what was published before, with a bar for each group.](/shots/display/publish.webp)

## Now, or all together

Without `activate_at`, each screen changes as soon as it has everything. With it, the screens get ready ahead and change together at that time. A screen that couldn’t get everything goes on with what it had, and is never left half changed.

## Who may see it

A layout and a group each say who they are for: everyone, staff, or a few. A layout for staff can’t go to a screen that everyone sees. Publishing refuses it.

## What the checks say

Every finding has a `code` for your program and a `message` for people. Errors stop the publishing. Warnings don’t.

| Code | Kind | What it means |
|---|---|---|
| `missing_playlist` | Error | A group or schedule names a playlist that isn’t there |
| `missing_layout` | Error | A playlist names a layout that isn’t there |
| `missing_asset` | Error | A picture or video of a layout, or the logo, isn’t there |
| `empty_playlist` | Error | A playlist has nothing in it |
| `visibility` | Error | A layout is for fewer people than the group’s screens |
| `too_large` | Error | There are more layouts than a screen can take at once |
| `nothing_to_show` | Warning | The group has no playlist and no schedule, so it shows the built-in welcome |
| `schedule_conflict` | Warning | Two schedules with the same priority are on at the same time |
| `service_not_followed` | Warning | A layout shows the running service, but the group doesn’t follow one |
| `no_screens` | Warning | The group has no screens yet |

**Look at publication, not at the status**

When an error stops it, the call itself still succeeds. The reply then has no `publication`.

## Go back

In a script, [RollBack](/display/api/scheduling/roll-back) publishes an earlier revision’s content again, at once, as a new revision. The pictures of a group’s last 20 revisions are always kept, so any of those can come back.
