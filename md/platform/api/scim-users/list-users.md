# List people

Lists the people this directory has named, or those a filter asks for. A directory uses it to find someone before it adds them.

`GET /scim/v2/{church}/Users`

A directory’s token

**It sees only its own.** A directory never learns who else is at the church. Look here for someone it hasn’t named, and the list is empty.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `Authorization` header, required | `Bearer` and the directory’s token. |
| `filter` in the query | Which people. All of SCIM’s filter language works, up to 4,096 characters. |
| `startIndex` in the query, number | The first to answer with, counted from 1. It is 1 if you leave it out. |
| `count` in the query, number | How many to answer with: 100 if you leave it out, and 200 at most. |
| `attributes` in the query | Only these attributes, with commas between. |
| `excludedAttributes` in the query | All attributes but these. `members` makes a list of large groups quick. |

## Response

`200`. A page of people.

| Field | What it is |
|---|---|
| `schemas` list of text | `urn:ietf:params:scim:api:messages:2.0:ListResponse`. |
| `totalResults` number | How many there are in all. |
| `startIndex` number | The first of these, counted from 1. |
| `itemsPerPage` number | How many are in this answer. |
| `Resources` list | The people. |
| `Resources[].id` text | Lumora’s id for them in this directory. It is not their account’s. |
| `Resources[].schemas` list of text | `urn:ietf:params:scim:schemas:core:2.0:User`. |
| `Resources[].userName` text | Their name in the directory, often an email address. No two of its people have the same one. |
| `Resources[].externalId` text | The directory’s own id for them. |
| `Resources[].name` object | Their name. |
| `Resources[].name.givenName` text | Their given name. |
| `Resources[].name.familyName` text | Their family name. |
| `Resources[].displayName` text | Their name, as it is shown. |
| `Resources[].active` true or false | Whether they work at the church. Off takes them out of it. On, if you leave it out. |
| `Resources[].emails` list | Where they are invited. The primary one is kept, or else the one for work, or else the first. Without any, `userName` is used. |
| `Resources[].emails[].value` text | The address. |
| `Resources[].emails[].type` text | `work`, in what Lumora answers. |
| `Resources[].emails[].primary` true or false | Whether it is the one to use. Lumora keeps one address. |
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
curl -G "https://watch.harborlight.example/scim/v2/harbor-light/Users" \
  --data-urlencode 'filter=userName eq "owen@harborlight.example"' \
  -H "Authorization: Bearer lw_scim_…"
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Users",
  "https://watch.harborlight.example"
);
url.searchParams.set("filter", "userName eq \"owen@harborlight.example\"");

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
url.path = "/scim/v2/harbor-light/Users"
url.queryItems = [
  .init(name: "filter", value: "userName eq \"owen@harborlight.example\""),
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
        "urn:ietf:params:scim:schemas:core:2.0:User"
      ],
      "id": "0199f3cc-7080-7293-8271-b4c5d6e7f801",
      "externalId": "81c2",
      "userName": "owen@harborlight.example",
      "name": {
        "givenName": "Owen",
        "familyName": "Tanaka"
      },
      "displayName": "Owen Tanaka",
      "active": true,
      "emails": [
        {
          "value": "owen@harborlight.example",
          "type": "work",
          "primary": true
        }
      ],
      "meta": {
        "resourceType": "User",
        "created": "2026-12-27T20:22:00Z",
        "lastModified": "2026-12-27T20:22:00Z",
        "location": "https://watch.harborlight.example/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801"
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
