# Change the plan

Add a song, a reading or a heading to a plan, move things around, or take them out.

![A plan in Present: the order of service with songs, scripture and announcements, and the service’s date, people and notes at the right.](/shots/present/plan.webp)

## Before you start

Your device needs the Producer role. Changes to a plan don’t need control of the slides.

## Do it

**Find the plan**

[ListPlans](/present/api/plans/list-plans) gives the ones to come, soonest first. [GetPlan](/present/api/plans/get-plan) gives one whole, with its items and its `revision`.

**Find what to add**

[Search](/present/api/library/search) looks through songs, presentations, media and plans. A reading needs no search: write it as a person would, like `John 3:16-18`.

**Send the change**

Call [AddItem](/present/api/plans/add-item), [MoveItem](/present/api/plans/move-item) or [RemoveItem](/present/api/plans/remove-item). Send the `revision` you read as `expected_revision`. The reply has the plan as it is now.

## If someone else changed it

When the plan isn’t at the revision you expected, nothing is changed and the call ends with `ABORTED`. The trailing metadata `lumora-error-reason` says `revision-mismatch`. Read the plan again and let the person look before you send the change once more.
