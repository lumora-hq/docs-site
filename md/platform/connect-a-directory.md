# Connect a directory

Let Entra ID, Okta or anything else that speaks SCIM 2.0 say who works at the church.

![The console’s Directories page: Entra ID, which has named two people, both invited, and one group](/shots/platform/directories.webp)

## Connect it

**Add it in Lumora**

In the console, under Identity, or with [Add](/platform/api/directories/add). Choose what its people are invited as. Any role but owner will do, and viewer is the safest. The token is shown once.

**Give the directory two things**

| | |
|---|---|
| Address | `https://watch.harborlight.example/scim/v2/harbor-light` |
| Token | `lw_scim_…`, sent as `Bearer` |

The server needs a public HTTPS address that the directory can reach.

**Check the connection**

[This call](/platform/api/scim-about/get-service-provider-config) changes nothing, and answers `401` if the token is wrong:

```bash
curl https://watch.harborlight.example/scim/v2/harbor-light/ServiceProviderConfig \
  -H "Authorization: Bearer $LUMORA_SCIM_TOKEN"
```

**Try one person first**

Everyone the directory names who isn’t a member yet gets an invitation by email. Look at who will come before you turn it on for all.

## What follows

| The directory | At the church |
|---|---|
| Adds someone | They are invited. If they are a member already, with a confirmed address, they are joined to it |
| Turns someone off, or deletes them | They leave the church at once, with their roles and logins |
| Turns someone on again | They are invited again |
| Turns off an owner | It is refused with `403`. An owner is never taken out this way |
| Adds a group | The church has a group that only the directory changes. The church chooses which apps it opens |

If an administrator removes someone here, they stay out, even while the directory still has them.

## Its settings

**Entra ID.** Make an enterprise application that isn’t in the gallery, and choose automatic provisioning. The tenant URL is the address, and the secret token is the token. Map `externalId` to `objectId`, and the work address to one that people read.

**Okta.** Make an app with SCIM provisioning and header authentication. The unique identifier is `userName`. Turn on creating users, updating them and deactivating them. Groups are sent by pushing them.

These follow the two products’ own settings. Neither has been tried against Lumora yet.

## People it can’t reach

A member who hasn’t confirmed their email address isn’t joined to the person in the directory, since anyone can type an address. Turning that person off doesn’t take the member out. [List the directory’s people](/platform/api/directories/list-people) to see who that is: they have `unmatched_user_ids`.

## Limits

A church has at most 5 directories, and each names at most 10,000 people. A church’s directories invite at most 500 people an hour, and fewer when the church is new to the server. Past that the answer is `429`, and the directory sends the rest on its next run.
