# List groups

Lists the groups this directory keeps, or those a filter asks for.

`GET /scim/v2/{church}/Groups`

A directory’s token

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and the directory’s token. |
| `filter` in the query | Which groups. All of SCIM’s filter language works, up to 4,096 characters. |
| `startIndex` in the query, number | The first to answer with, counted from 1. It is 1 if you leave it out. |
| `count` in the query, number | How many to answer with: 100 if you leave it out, and 200 at most. |
| `attributes` in the query | Only these attributes, with commas between. |
| `excludedAttributes` in the query | All attributes but these. `members` makes a list of large groups quick. |

## Response

`200`. A page of groups.

| Field | What it is |
|---|---|
| `schemas` list of text | `urn:ietf:params:scim:api:messages:2.0:ListResponse`. |
| `totalResults` number | How many there are in all. |
| `startIndex` number | The first of these, counted from 1. |
| `itemsPerPage` number | How many are in this answer. |
| `Resources` list | The groups. |
| `Resources[].id` text | Lumora’s id for it. |
| `Resources[].schemas` list of text | `urn:ietf:params:scim:schemas:core:2.0:Group`. |
| `Resources[].displayName` text | The group’s name, at most 80 characters. No two of the church’s groups have the same one. |
| `Resources[].externalId` text | The directory’s own id for it. |
| `Resources[].members` list | Its people, at most 2,000. Each must be someone this directory has named. |
| `Resources[].members[].value` text | The person’s `id`, as Lumora answered it. |
| `Resources[].members[].$ref` text | Their address, in what Lumora answers. |
| `Resources[].members[].type` text | `User`, in what Lumora answers. |
| `Resources[].meta` object | Lumora’s own notes on it. What you send here is ignored. |
| `Resources[].meta.resourceType` text | `User` or `Group`. |
| `Resources[].meta.created` time | When the directory first named it. |
| `Resources[].meta.lastModified` time | When it was last changed. |
| `Resources[].meta.location` text | Its address. |

## Errors

[What an error looks like](/platform/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | `invalidFilter`. The filter can’t be read. |
| `401`  | The token is missing, wrong or replaced, or the directory is turned off. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl -G "https://watch.harborlight.example/scim/v2/harbor-light/Groups" \
  --data-urlencode 'filter=displayName eq "Welcome desk"' \
  -H "Authorization: Bearer lw_scim_…"
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Groups",
  "https://watch.harborlight.example"
);
url.searchParams.set("filter", "displayName eq \"Welcome desk\"");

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
url.path = "/scim/v2/harbor-light/Groups"
url.queryItems = [
  .init(name: "filter", value: "displayName eq \"Welcome desk\""),
]

var request = URLRequest(url: url.url!)
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")

let (data, _) = try await URLSession.shared
  .data(for: request)
```

200:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:ListResponse"
  ],
  "totalResults": 1,
  "startIndex": 1,
  "itemsPerPage": 1,
  "Resources": [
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
  ]
}
```

400:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "400",
  "detail": "One of eq, ne, co, sw, ew, gt, ge, lt, le and pr is needed: the filter ends too soon.",
  "scimType": "invalidFilter"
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
