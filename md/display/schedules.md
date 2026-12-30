# Schedules

Which playlist is on when, which one wins, and what happens when the clocks change.

## What plays first

A screen shows the first of these that there is:

1. An emergency message
2. A message
3. What its group shows during [a service in Lumora Present](/display/follow-present)
4. A schedule
5. The group’s usual playlist
6. The built-in welcome

If two schedules are on at once, the higher `priority` wins. If those are the same, the one that started later does. Publishing warns you about two with the same priority, since nobody chose between them.

![The Schedules page in the Mac app: a list with Night of prayer, Rehearsal week, Sunday morning and Youth night, and a week calendar for the group Lobby with Sunday morning from 8:00 to 12:45.](/shots/display/schedules.webp)

## Write a rule

In the Mac app, press the plus under **Schedules**, choose a playlist, groups, days and times, and publish.

In a script, a rule looks like this. This one plays every Sunday from 8:00 to 12:45, from 3 January 2027 on:

```json
{
  "start_date": "2027-01-03",
  "weekdays": [7],
  "start_minute": 480,
  "end_minute": 765
}
```

- Minutes are counted from midnight: `480` is 8:00. The end isn’t part of it: at 12:45 the next thing is on.
- `1` is Monday and `7` is Sunday. Without `weekdays` it plays every day.
- `end_date` is the last day it may start on. Without it, it goes on.
- If the end isn’t after the start, it ends the next day. Friday 21:00 to 6:00 is one night, and belongs to Friday. The same minute twice is a whole day.

Save it with [SaveSchedule](/display/api/scheduling/save-schedule), then [publish](/display/publish).

## Whose time

A schedule goes by the time zone of each group it plays on. A schedule on groups in two time zones starts at 8:00 in each.

When the clocks go **forward**, a time that is skipped moves on by as much. If 2:00 becomes 3:00, then 2:30 to 2:50 plays from 3:30 to 3:50.

When they go **back**, some times come twice. A schedule starts at the first and ends at the second, so nothing is missing in between.

Screens go by the server’s clock, also while the network is gone.

## See it before you publish

[PreviewSchedule](/display/api/scheduling/preview-schedule) says what a group would play over up to 31 days. It goes by the schedules as they are saved now, published or not. It doesn’t know about messages or services.
