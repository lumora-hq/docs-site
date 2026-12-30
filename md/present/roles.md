# Roles and control

What each role may do, how one device takes control, and what a person has to confirm.

## Choose a role

Each role can do what the ones above it can. Ask for the least your app needs. The person at the Mac decides, and can change it later.

| Role | Adds |
|---|---|
| Viewer | See the slides, the plan, the library and the status. Offer a notebook, a page to write on or a drawing over the slide. |
| Presenter | Next, Previous, GoToSlide and Start |
| Operator | Stop, black, clear, freeze, messages, media and timers |
| Producer | Load a plan, and change it |
| Administrator | Take control from another device |

The status carries the device’s `role`, which may change while you are connected.

## One device at a time

A church can choose that only one device controls the slides at a time. `Session.lease_required` says whether it does.

Take control with [AcquireLease](/present/api/sessions/acquire-lease) and give it back with [ReleaseLease](/present/api/sessions/release-lease). The status says who has it: `lease_holder`, and `lease_is_mine`. Changes to a plan don’t need it.

Keep the status stream open while you have control. When the stream is gone for 15 seconds, so is control.

![The Lumora remote on an iPhone: a line says that Pastor’s iPad has control, and the buttons are dimmed.](/shots/present/remote-lease.webp)

## Ask before the big ones

A church can also choose which commands a person must confirm. `Session.confirmation_required` lists them by these names. Ask the person, then send the command with `confirmed` set.

| Name | Command |
|---|---|
| `black-all` | [SetBlack](/present/api/outputs/set-black), when it turns black on |
| `clear` | [SetClear](/present/api/outputs/set-clear), when it turns clear on |
| `freeze` | [SetFrozen](/present/api/outputs/set-frozen), when it freezes |
| `stop` | [Stop](/present/api/presentation/stop) |
| `present-plan` | [PresentPlan](/present/api/presentation/present-plan) |
| `remove-item` | [RemoveItem](/present/api/plans/remove-item) |

`black-all` is on unless the church turns it off.
