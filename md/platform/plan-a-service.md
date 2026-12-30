# Plan a service

What happens in a service, in order, with a clock that works out when each part begins.

**Plans** is in the console’s side bar, on every server. A plan has a day, the times of its services, and one run sheet that they share. Change it as often as you like. The people who run the service see it when you publish it.

![A plan in the console: its times, and a run sheet with a welcome, songs, a reading and the message, each with its length and when it starts](/shots/platform/plan.webp)

A producer, media manager, administrator or owner plans. Someone whose role is for some campuses plans for those. An operator reads what is published.

## Make one

**Start it**

Choose **Plans**, then **New plan**. Give its **Date** and **Campus**. Under **Start from**, choose **Another plan**, **A template** or **Nothing**. Then choose **Make the plan**.

The church needs a time zone first, under **Settings › Church**.

**Fill the run sheet**

Choose **Add an item**. Say what it is: a song, a reading, the message, media, a heading or something else. Give its **Length** as minutes and seconds, such as `5:00`. **Add and start another** goes straight to the next.

A song has a **Key**, an **Arrangement**, its **Authors** and a **CCLI number**. It has no words or chords.

**Put it in order**

Drag an item by its grip, or move it with the arrow keys. In its form, **Goes after** does the same. **Add a time** is for a second service, a rehearsal or when the team arrives. With two services, choose one to see its clock.

**Publish it**

**Publish** makes a revision, which never changes after that. Go on editing, and you change your draft. The list says **Changed since revision 1** until you publish again.

![The window Publish revision 2, which lists one new item, says that operators see revision 2 from now on, and that revision 1 stays as it was](/shots/platform/plan-publish.webp)

![The Plans page: the plans that are coming up, each with its times and whether it is published](/shots/platform/plans.webp)

## Use it again

**Copy to another date** takes the times, the run sheet and the notes. **Save as a template** keeps them without a day.

**Actions › Put this plan away** takes a plan out of the lists. Find it again under **Put away**, and choose **Bring it back**.

## Print it

**Print** makes a black and white page with a column of clocks for each service. Choose the revision, or your draft. Every page of a draft is marked “Draft”.

## From a script

It is gRPC, `lumora.plan.v1`, on the same server and with the same [token](/platform/get-a-token) as the Admin API. Its rules are the same too. To make a plan and fill it:

1. [Create](/platform/api/plans/create) it, or [Copy](/platform/api/plans/copy) last week’s to a new day.
2. [Save its items](/platform/api/plans/save-items), with the plan’s `version` as `expected_version`. You make up a UUID for each.
3. [Publish](/platform/api/plans/publish) it, with the version you now have.

```bash
grpcurl \
  -import-path proto -proto lumora/plan/v1/plan.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{"church_id": "harbor-light", "filter": "PLAN_FILTER_COMING_UP"}' \
  watch.harborlight.example:443 \
  lumora.plan.v1.PlanService/List
```

Send times as they are on the wall, such as `09:00`. They are in the plan’s own time zone, and stay so when the clocks change.

**Not there yet**

Plans have no teams or volunteers, and send nobody an invitation. Lumora Present can’t fetch them yet either. The contract has fields for people already, and they stay empty.
