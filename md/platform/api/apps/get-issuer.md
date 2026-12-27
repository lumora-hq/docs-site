# ConnectedAppService.GetIssuer

Gives what another app needs to know to log people in with Lumora: the addresses and the church’s signing keys.

`gRPC lumora.platform.v1.ConnectedAppService/GetIssuer`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |

## Reply

| Field | What it is |
|---|---|
| `issuer` string | The church’s issuer: “https://watch.harborlight.example/id/harbor-light”. It never changes once an app is connected. Empty if this server can’t be one: `problem` says why. |
| `discovery_url` string | Where an app finds all the rest. Many ask for this alone. |
| `authorization_url` string | Where an app sends people to log in. |
| `token_url` string | Where an app exchanges its code for tokens. |
| `userinfo_url` string | Where an app asks who somebody is. |
| `keys_url` string | Where the signing keys are published. |
| `keys` list of IssuerKey | The signing keys, newest first. None before the first app is connected. |
| `problem` string | What is wrong, for a person. Empty when nothing is. |
| `logout_url` string | Where an app sends someone to log out. |
| `saml` bool | Whether this server takes SAML apps. It does only if whoever runs it turned that on. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### IssuerKey

One of the church’s signing keys, without its private half.

| Field | What it is |
|---|---|
| `key_id` string | The key’s id. |
| `state` IssuerKeyState | Where it stands. |
| `created_at` timestamp | When it was made. |
| `signs_from` timestamp | When it begins to sign. |
| `published_until` timestamp | When it is not published any more. Not set for the newest. |

### IssuerKeyState

Where a signing key is in its life.

| Value | What it means |
|---|---|
| `ISSUER_KEY_STATE_UNSPECIFIED` 0 |  |
| `ISSUER_KEY_STATE_NEXT` 1 | Published, and signs later. |
| `ISSUER_KEY_STATE_SIGNING` 2 | It signs. |
| `ISSUER_KEY_STATE_LEAVING` 3 | Still published, for what it signed. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/connected_app.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ConnectedAppService/GetIssuer
```

Proto:

```
message GetIssuerRequest {
  string church_id = 1;
}

message GetIssuerResponse {
  string issuer = 1;
  string discovery_url = 2;
  string authorization_url = 3;
  string token_url = 4;
  string userinfo_url = 5;
  string keys_url = 6;
  repeated IssuerKey keys = 7;
  string problem = 8;
  string logout_url = 9;
  bool saml = 10;
}
```

Reply:

```
{
  "issuer": "https://watch.harborlight.example/id/harbor-light",
  "discovery_url": "https://watch.harborlight.example/id/harbor-light/.well-known/openid-configuration",
  "authorization_url": "https://watch.harborlight.example/id/harbor-light/authorize",
  "token_url": "https://watch.harborlight.example/id/harbor-light/token",
  "userinfo_url": "https://watch.harborlight.example/id/harbor-light/userinfo",
  "keys_url": "https://watch.harborlight.example/id/harbor-light/keys",
  "keys": [
    {
      "key_id": "0199f3b8-2b31-7a4d-8e21-6f7081920a02",
      "state": "ISSUER_KEY_STATE_SIGNING",
      "created_at": "2026-12-27T20:21:45Z",
      "signs_from": "2026-12-27T20:21:45Z"
    }
  ],
  "logout_url": "https://watch.harborlight.example/id/harbor-light/logout"
}
```
