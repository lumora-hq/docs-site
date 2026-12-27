# Replace a group

Replaces a group’s name and people.

`PUT /scim/v2/{church}/Groups/{id}`

A directory’s token

**Two things stay.** If you leave out `members` or `externalId`, it stays as it was. Send an empty list to take everyone out.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The group’s id, as Lumora answered it. |
| `Authorization` header, required | `Bearer` and the directory’s token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `schemas` list of text | `urn:ietf:params:scim:schemas:core:2.0:Group`. |
| `displayName` text, required | The group’s name, at most 80 characters. No two of the church’s groups have the same one. |
| `externalId` text | The directory’s own id for it. |
| `members` list | Its people, at most 2,000. Each must be someone this directory has named. |
| `members[].value` text | The person’s `id`, as Lumora answered it. |
| `members[].$ref` text | Their address, in what Lumora answers. |
| `members[].type` text | `User`, in what Lumora answers. |

## Response

`200`. The group, as it is now.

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
| `400`  | `invalidSyntax`, `invalidValue`. The body isn’t what this call takes. |
| `401`  | The token is missing, wrong or replaced, or the directory is turned off. |
| `403`  | The church is suspended, or has 200 groups, or the group would have more than 2,000 people. |
| `404`  | This directory keeps no group by that id. |
| `409`  | `uniqueness`. The church has a group with this name. |
| `413`  | The body is larger than 1 MiB. |
| `415`  | The body isn’t `application/scim+json` or `application/json`. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01" \
  -H "Authorization: Bearer lw_scim_…" \
  -H "Content-Type: application/scim+json" \
  -d '{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Group"
  ],
  "externalId": "g-20",
  "displayName": "Welcome desk",
  "members": [
    {
      "value": "0199f3cc-7080-7293-8271-b4c5d6e7f801"
    }
  ]
}'
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01",
  "https://watch.harborlight.example"
);

const answer = await fetch(url, {
  method: "PUT",
  headers: {
    "Authorization": "Bearer lw_scim_…",
    "Content-Type": "application/scim+json",
  },
  body: JSON.stringify({
    "schemas": [
      "urn:ietf:params:scim:schemas:core:2.0:Group"
    ],
    "externalId": "g-20",
    "displayName": "Welcome desk",
    "members": [
      {
        "value": "0199f3cc-7080-7293-8271-b4c5d6e7f801"
      }
    ]
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")
request.setValue("application/scim+json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Group"
  ],
  "externalId": "g-20",
  "displayName": "Welcome desk",
  "members": [
    {
      "value": "0199f3cc-7080-7293-8271-b4c5d6e7f801"
    }
  ]
}
"""#.utf8)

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

400:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "400",
  "detail": "userName is needed.",
  "scimType": "invalidValue"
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

409:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "409",
  "detail": "The church has a group called “Band” already.",
  "scimType": "uniqueness"
}
```
