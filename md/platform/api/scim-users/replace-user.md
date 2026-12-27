# Replace a person

Replaces what the directory says of someone.

`PUT /scim/v2/{church}/Users/{id}`

A directory’s token

**Two things stay.** If you leave out `active` or `externalId`, it stays as it was. Anything else you leave out is cleared.

## Request

| Name | What it is |
|---|---|
| `church` in the path, required | The church’s id. |
| `id` in the path, required | The person’s id, as Lumora answered it. |
| `Authorization` header, required | `Bearer` and the directory’s token. |

### Body

Sent as JSON.

| Field | What it is |
|---|---|
| `schemas` list of text | `urn:ietf:params:scim:schemas:core:2.0:User`. |
| `userName` text, required | Their name in the directory, often an email address. No two of its people have the same one. |
| `externalId` text | The directory’s own id for them. |
| `name` object | Their name. |
| `name.givenName` text | Their given name. |
| `name.familyName` text | Their family name. |
| `displayName` text | Their name, as it is shown. |
| `active` true or false | Whether they work at the church. Off takes them out of it. On, if you leave it out. |
| `emails` list | Where they are invited. The primary one is kept, or else the one for work, or else the first. Without any, `userName` is used. |
| `emails[].value` text | The address. |
| `emails[].type` text | `work`, in what Lumora answers. |
| `emails[].primary` true or false | Whether it is the one to use. Lumora keeps one address. |

## Response

`200`. The person, as they are now.

| Field | What it is |
|---|---|
| `id` text | Lumora’s id for them in this directory. It is not their account’s. |
| `schemas` list of text | `urn:ietf:params:scim:schemas:core:2.0:User`. |
| `userName` text | Their name in the directory, often an email address. No two of its people have the same one. |
| `externalId` text | The directory’s own id for them. |
| `name` object | Their name. |
| `name.givenName` text | Their given name. |
| `name.familyName` text | Their family name. |
| `displayName` text | Their name, as it is shown. |
| `active` true or false | Whether they work at the church. Off takes them out of it. On, if you leave it out. |
| `emails` list | Where they are invited. The primary one is kept, or else the one for work, or else the first. Without any, `userName` is used. |
| `emails[].value` text | The address. |
| `emails[].type` text | `work`, in what Lumora answers. |
| `emails[].primary` true or false | Whether it is the one to use. Lumora keeps one address. |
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
| `403`  | They are an owner, or the church is suspended, or the directory has named 10,000 people. |
| `404`  | This directory has named nobody by that id. |
| `409`  | `uniqueness`. The directory has named someone else with this `userName` or address. |
| `413`  | The body is larger than 1 MiB. |
| `415`  | The body isn’t `application/scim+json` or `application/json`. |
| `429`  | More than 1,500 requests in a minute, or 500 invitations in an hour. Wait as long as `Retry-After` says. |
| `503`  | The server can’t answer now. Try again. |

cURL:

```
curl -X PUT "https://watch.harborlight.example/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801" \
  -H "Authorization: Bearer lw_scim_…" \
  -H "Content-Type: application/scim+json" \
  -d '{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:User"
  ],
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
  ]
}'
```

JavaScript:

```
const url = new URL(
  "/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801",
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
      "urn:ietf:params:scim:schemas:core:2.0:User"
    ],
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
    ]
  }),
});
if (!answer.ok) throw new Error(await answer.text());
```

Swift:

```
var url = URLComponents(string: "https://watch.harborlight.example")!
url.path = "/scim/v2/harbor-light/Users/0199f3cc-7080-7293-8271-b4c5d6e7f801"

var request = URLRequest(url: url.url!)
request.httpMethod = "PUT"
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")
request.setValue("application/scim+json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:User"
  ],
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
  "detail": "This directory has named nobody by that id."
}
```

409:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "409",
  "detail": "This directory has named someone else with this userName.",
  "scimType": "uniqueness"
}
```
