# ConnectedAppService.Add

Connects an app that people log in to with Lumora. Its id is its client id.

`gRPC lumora.platform.v1.ConnectedAppService/Add`

Owner or administrator · One request, one reply

**Shown once.** The server keeps only a fingerprint of the secret. Store it now. If the answer is lost, a retry comes back without it: ask for [another](/platform/api/apps/new-secret).

**Then give it to people.** Nobody can open a new app until you [give it to them](/platform/api/apps/assign).

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `kind` ConnectedAppKind | Whether it can keep a secret. |
| `choices` ConnectedAppChoices, required | What the church chooses for it. |

## Reply

| Field | What it is |
|---|---|
| `app` ConnectedApp | The app, as it is now. |
| `secret` string | Shown now and never again. Empty on a retry, and for an app that keeps none. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `ALREADY_EXISTS` ALREADY_EXISTS | Another app has this name. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `NO_ISSUER` FAILED_PRECONDITION | The server has no public HTTPS address to give to apps. |
| `TOO_MANY_APPS` FAILED_PRECONDITION | A church has at most 100 apps. |
| `TAKES_NO_SAML` FAILED_PRECONDITION | This server takes no SAML apps. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### ConnectedAppKind

Whether an app can keep a secret.

| Value | What it means |
|---|---|
| `CONNECTED_APP_KIND_UNSPECIFIED` 0 | Not set: one that runs on a server. |
| `CONNECTED_APP_KIND_SERVER` 1 | It runs on a server, and keeps a secret. |
| `CONNECTED_APP_KIND_PUBLIC` 2 | It runs where anyone can read it, in a page’s script or on a phone. It has no secret, and must use PKCE. |
| `CONNECTED_APP_KIND_SAML` 3 | It speaks SAML and not OpenID Connect, and is given a certificate in place of a secret. Refused on a server that takes no SAML. |

### ConnectedAppChoices

What a church chooses for an app.

| Field | What it is |
|---|---|
| `name` string | “Volunteer rota”. 1 to 80 characters, one line. No two of a church’s apps have the same name, in any case. |
| `open_url` string | Where people open it: “https://rota.example.org”. An HTTPS address, for their own list of apps. Empty: it is not on that list. |
| `redirect_uris` list of string | Where it has people sent back to, as the app says. 1 to 10 addresses, each compared as a whole. HTTPS, except on the person’s own computer (`http://localhost`, `http://127.0.0.1`). |
| `tells_name` bool | Whether it is told a person’s name. It always gets an id for them that is this church’s alone. |
| `tells_email` bool | Whether it is told their email address. |
| `tells_groups` bool | Whether it is told the names of the church’s groups they are in. |
| `needs_second_step` bool | Whether they must have passed a second step to open it. |
| `logout_redirect_uris` list of string | Where the app may have people sent back to once they have logged out, as the app says. None, or up to 10 addresses, by the rules of `redirect_uris`. Without one, someone the app sends here to log out stays here. |
| `logout_url` string | Where the app is told that somebody logged out of Lumora, or may not open it any more, so that it logs them out as well: its “back-channel logout” address. HTTPS, and not one of this server’s own network. Empty: it is not told. |
| `saml` SamlChoices | For a SAML app, which needs it, and for no other. |

### ConnectedApp

An app that people log in to with Lumora.

| Field | What it is |
|---|---|
| `app_id` string | Its id, which is its client id too. |
| `kind` ConnectedAppKind | Whether it keeps a secret. |
| `choices` ConnectedAppChoices | What the church chose for it. |
| `enabled` bool | Whether it is on. |
| `version` string | What Update names as `expected_version`. |
| `created_at` timestamp | When it was made. |
| `secret_made_at` timestamp | When its secret was made. Not set for one that keeps none. |
| `last_used_at` timestamp | When someone last logged in to it. |
| `people` int32 | How many members may open it, by themselves or by a group. |
| `logout_problem` string | Why the app couldn’t be told the last time somebody logged out. Empty once it could. |
| `logout_problem_at` timestamp | When that was. |
| `saml` ConnectedAppSaml | For a SAML app alone. |

### SamlChoices

What a church chooses for a SAML app beside the rest.

| Field | What it is |
|---|---|
| `entity_id` string | What the app calls itself: its entity ID, or audience. 1 to 500 characters with no space, letter by letter as the app has it. |
| `name_id` SamlNameId | What it knows people by. |

### ConnectedAppSaml

What a SAML app must be told of the church.

| Field | What it is |
|---|---|
| `entity_id` string | Who the church is to this app: its entity ID, or issuer. Many apps read the rest from this address. It never changes. |
| `login_url` string | Where the app sends people to log in. Somebody who opens it goes on to the app. |
| `certificates` list of ConnectedAppCertificate | The one that signs first, then the one that waits, if any. |
| `problem` string | Why nobody can log in to it as things are. Empty if they can. |

### SamlNameId

Whom a SAML app knows people by.

| Value | What it means |
|---|---|
| `SAML_NAME_ID_UNSPECIFIED` 0 | Not set: their id. |
| `SAML_NAME_ID_ID` 1 | The id a person has at this church’s apps, which never changes. |
| `SAML_NAME_ID_EMAIL` 2 | Their email address, which the app is then told. Someone whose address isn’t confirmed can’t open the app. |

### ConnectedAppCertificate

What a SAML app checks logins with. Never the key.

| Field | What it is |
|---|---|
| `certificate_id` string | The certificate’s id. |
| `pem` string | As text, to give to the app: “-----BEGIN CERTIFICATE-----” and so on. |
| `fingerprint` string | Its SHA-256: “AB:CD:EF” and so on, to compare with what the app shows. |
| `signs` bool | Whether logins are signed with it now. If not, it waits (UseCertificate). |
| `created_at` timestamp | When it was made. |
| `expires_at` timestamp | Some apps let nobody in after this. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/connected_app.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c420a",
  "church_id": "harbor-light",
  "kind": "CONNECTED_APP_KIND_SERVER",
  "choices": {
    "name": "Volunteer rota",
    "open_url": "https://rota.harborlight.example",
    "redirect_uris": [
      "https://rota.harborlight.example/login/callback"
    ],
    "tells_name": true,
    "tells_email": true
  }
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ConnectedAppService/Add
```

Proto:

```
message AddConnectedAppRequest {
  string idempotency_key = 1;
  string church_id = 2;
  ConnectedAppKind kind = 3;
  ConnectedAppChoices choices = 4;
}

message AddConnectedAppResponse {
  ConnectedApp app = 1;
  string secret = 2;
}
```

Reply:

```
{
  "app": {
    "app_id": "0199f3b8-2b30-7a4d-8e21-6f7081920a01",
    "kind": "CONNECTED_APP_KIND_SERVER",
    "choices": {
      "name": "Volunteer rota",
      "open_url": "https://rota.harborlight.example",
      "redirect_uris": [
        "https://rota.harborlight.example/login/callback"
      ],
      "tells_name": true,
      "tells_email": true
    },
    "enabled": true,
    "version": "1",
    "created_at": "2026-12-27T20:21:45Z",
    "secret_made_at": "2026-12-27T20:21:45Z"
  },
  "secret": "lw_as_…"
}
```
