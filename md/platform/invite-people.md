# Invite people

And give them roles. Nobody is added to a church. They are asked, and they accept.

![The console’s Invite someone window, with an email address and a list of roles to choose from](/shots/platform/invite.webp)

## Invite someone

[Invite](/platform/api/people/invite) takes an address and at least one role. An owner or administrator may call it, and only an owner may invite an owner.

```json
{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c402a",
  "church_id": "harbor-light",
  "email": "pat@harborlight.example",
  "roles": ["ROLE_PRODUCER"]
}
```

They get an email with a link that works for 14 days. Once they accept, they are a member with those roles. Inviting the same address again sends a new link, and the old one stops working.

To see who hasn’t answered, [list the people](/platform/api/people/list). The first page has the open `invitations`.

## Only for some campuses

A role can be for some campuses only. Its holder changes what belongs to those campuses alone, and can read everything:

```json
{
  "roles": ["ROLE_PRODUCER"],
  "limits": [{ "role": "ROLE_PRODUCER", "campus_ids": ["downtown"] }]
}
```

Owner, administrator and viewer are always for the whole church.

## Change what someone may do

**Read them**

[Get](/platform/api/people/get) the member, and keep their `version`, `roles` and `limits`.

**Send all of it back, changed**

[Set their roles](/platform/api/people/set-roles). What you send replaces what they had. If a role they keep is limited, send its limit too, or name the role in `whole_church` to lift it.

## See who is ready

![The console’s People page: one owner with a second step on, and five staff marked No second step](/shots/platform/people.webp)

`has_second_step` says the same for each member. Someone without one sets it up when they next log in to the console.

## When someone leaves

[Remove](/platform/api/people/remove) takes them out at once: their roles, their logins and the invitations they made. Their account stays, since they may belong to another church. A church’s last owner can’t be removed.
