# ConnectedAppService.Get

Reads one app, with the people and groups it is given to.

`gRPC lumora.platform.v1.ConnectedAppService/Get`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `app_id` string, required | The app’s id. |

## Reply

| Field | What it is |
|---|---|
| `app` ConnectedApp | The app, as it is now. |
| `people` list of ConnectedAppPerson | By name. At most 2000. |
| `groups` list of Group | By name. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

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

### ConnectedAppPerson

A member an app is given to by themselves.

| Field | What it is |
|---|---|
| `user_id` string | The person’s id. |
| `name` string | What they are called. |
| `email` string | Their email address. |
| `subject` string | Their id at the church’s apps, for a SAML app that must be told it beforehand. Only in `ConnectedAppService.Get`. |

### Group

A named set of a church’s members.

| Field | What it is |
|---|---|
| `group_id` string | The group’s id. |
| `name` string | “Band”. 1 to 80 characters, one line. |
| `version` string | What Rename names as `expected_version`. |
| `people` int32 | How many members are in it. |
| `apps` int32 | How many apps are given to it. |
| `created_at` timestamp | When it was made. |
| `directory_name` string | The directory that keeps it, if one does. Its name and people are then changed there. |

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

### ConnectedAppSaml

What a SAML app must be told of the church.

| Field | What it is |
|---|---|
| `entity_id` string | Who the church is to this app: its entity ID, or issuer. Many apps read the rest from this address. It never changes. |
| `login_url` string | Where the app sends people to log in. Somebody who opens it goes on to the app. |
| `certificates` list of ConnectedAppCertificate | The one that signs first, then the one that waits, if any. |
| `problem` string | Why nobody can log in to it as things are. Empty if they can. |

### SamlChoices

What a church chooses for a SAML app beside the rest.

| Field | What it is |
|---|---|
| `entity_id` string | What the app calls itself: its entity ID, or audience. 1 to 500 characters with no space, letter by letter as the app has it. |
| `name_id` SamlNameId | What it knows people by. |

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

### SamlNameId

Whom a SAML app knows people by.

| Value | What it means |
|---|---|
| `SAML_NAME_ID_UNSPECIFIED` 0 | Not set: their id. |
| `SAML_NAME_ID_ID` 1 | The id a person has at this church’s apps, which never changes. |
| `SAML_NAME_ID_EMAIL` 2 | Their email address, which the app is then told. Someone whose address isn’t confirmed can’t open the app. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/connected_app.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "app_id": "0199f3b8-2b30-7a4d-8e21-6f7081920a01"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ConnectedAppService/Get
```

Proto:

```
message GetConnectedAppRequest {
  string church_id = 1;
  string app_id = 2;
}

message GetConnectedAppResponse {
  ConnectedApp app = 1;
  repeated ConnectedAppPerson people = 2;
  repeated Group groups = 3;
}
```
