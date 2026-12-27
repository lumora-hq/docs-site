# Change a group

Puts people in a group, takes them out, or changes its name.

`PATCH /scim/v2/{church}/Groups/{id}`

A directory’s token

**Taking one person out.** Use `remove` with the path `members[value eq "…"]`, with their `id`.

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
| `schemas` list of text | `urn:ietf:params:scim:api:messages:2.0:PatchOp`. |
| `Operations` list, required | The changes, in order. All of them are made, or none. |
| `Operations[].op` text, required | `add`, `replace` or `remove`, in any case. |
| `Operations[].path` text | What to change: `active`, `name.givenName`, `emails[type eq "work"].value`. Leave it out and `value` is an object of attributes. `remove` needs one. |
| `Operations[].value` any | The new value. |

## Response

`204`. It is changed.

## Errors

[What an error looks like](/platform/errors) is the same everywhere.

| Code | When |
|---|---|
| `400`  | `invalidSyntax`, `invalidPath`, `invalidValue`, `noTarget` or `mutability`. An operation can’t be read, or names what isn’t there or can’t be changed. |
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
curl -X PATCH "https://watch.harborlight.example/scim/v2/harbor-light/Groups/0199f3d4-91a0-74b5-9491-d6e7f8091a01" \
  -H "Authorization: Bearer lw_scim_…" \
  -H "Content-Type: application/scim+json" \
  -d '{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:PatchOp"
  ],
  "Operations": [
    {
      "op": "add",
      "path": "members",
      "value": [
        {
          "value": "0199f3cc-7080-7293-8271-b4c5d6e7f801"
        }
      ]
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
  method: "PATCH",
  headers: {
    "Authorization": "Bearer lw_scim_…",
    "Content-Type": "application/scim+json",
  },
  body: JSON.stringify({
    "schemas": [
      "urn:ietf:params:scim:api:messages:2.0:PatchOp"
    ],
    "Operations": [
      {
        "op": "add",
        "path": "members",
        "value": [
          {
            "value": "0199f3cc-7080-7293-8271-b4c5d6e7f801"
          }
        ]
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
request.httpMethod = "PATCH"
request.setValue("Bearer lw_scim_…", forHTTPHeaderField: "Authorization")
request.setValue("application/scim+json", forHTTPHeaderField: "Content-Type")
request.httpBody = Data(#"""
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:PatchOp"
  ],
  "Operations": [
    {
      "op": "add",
      "path": "members",
      "value": [
        {
          "value": "0199f3cc-7080-7293-8271-b4c5d6e7f801"
        }
      ]
    }
  ]
}
"""#.utf8)

let (data, _) = try await URLSession.shared
  .data(for: request)
```

400:

```
{
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "status": "400",
  "detail": "A PATCH has a list of Operations.",
  "scimType": "invalidSyntax"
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
