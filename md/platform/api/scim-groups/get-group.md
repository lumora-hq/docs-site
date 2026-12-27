# Read a group

Reads one group, with its people.

`GET /scim/v2/{church}/Groups/{id}`

A directory’s token

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The group’s id, as Lumora answered it. |
| `Authorization` header, required | `Bearer` and the directory’s token. |
| `attributes` in the query | Only these attributes, with commas between. |
| `excludedAttributes` in the query | All attributes but these. `members` makes a list of large groups quick. |

## Response

`200`. The group.

| Field | What it is |
|---|---|
| `id` text | Lumora’s id for it. |
| `schemas` list of text | `urn:ietf:params:scim:schemas:core:2.0:Group`. |
| `displayName` text | The group’s name, at most 80 characters. No two of the church’s groups have the same one. |
| `externalId` text | The directory’s own id for it. |
| `members` list | Its people, at most 2,000. Each must be someone this directory has named. |
| `members[].value` text | The person’s `id`, as Lumora answered it. |
| `members[].$ref` text | Their address, in what Lumora answers. |
| `members[].type` text | `User`, in what Lumora answers. |
| `meta` object | Lumora’s own notes on it. What you send here is ignored. |
| `meta.resourceType` text | `User` or `Group`. |
| `meta.created` time | When the directory first named it. |
| `meta.lastModified` time | When it was last changed. |
| `meta.location` text | Its address. |

## Errors

[What an error looks like](/platform/errors) is the same everywhere.

| Code | When |
|---|---|
| `401`  | The token is missing, wrong or replaced, or the directory is turned off. |
| `404`  | This directory keeps no group by that id. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl "https://watch.harborlight.example/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01" \
  -H "Authorization: Bearer lw_scim_…"
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  headers: {
    "Authorization": "Bearer lw_scim_…",
  },
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01"

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Group"
  ],
  "id": "0199f3d4-91a0-74b5-9491-d6e7f8091a01",
  "externalId": "g-20",
  "displayName": "Welcome desk",
  "members": [
    {
      "value": "0199f3cc-7080-7293-8271-b4c5d6e7f801",
      "$ref": "https://watch.harborlight.example/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801",
      "type": "User"
    }
  ],
  "meta": {
    "resourceType": "Group",
    "created": "2026-12-27T20:22:00Z",
    "lastModified": "2026-12-27T20:22:00Z",
    "location": "https://watch.harborlight.example/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01"
  }
}
```

401:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "401",
  "detail": "This is no directory’s token for this address."
}
```

404:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "404",
  "detail": "This directory keeps no group by that id."
}
```
