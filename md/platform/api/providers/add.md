# ProviderService.Add

Adds a way to log in with accounts from elsewhere, such as the church’s Google or Microsoft accounts.

`gRPC lumora.platform.v1.ProviderService/Add`

Owner or administrator · One request, one reply

**Never send a secret.** A client secret isn’t taken over the network. Whoever runs the server registers it with `lumora-admin secret add`, and you give its name in `client_secret_name`.

**What can’t change.** The issuer, keys, client and audiences are fixed. To change one, add another provider and turn this one off.

**Owners and owners.** Only an owner may let a provider give the owner role.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `provider_id` string | Letters, digits, `-` and `_`, at most 64; not “local”. |
| `spec` ProviderSpec, required | The provider. |

## Reply

| Field | What it is |
|---|---|
| `provider` Provider | The provider, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `SECRET_REFUSED` INVALID_ARGUMENT | You sent a secret, or said where one is kept. |
| `ALREADY_EXISTS` ALREADY_EXISTS | The id is taken. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### ProviderSpec

What a church enters to add a provider.

| Field | What it is |
|---|---|
| `preset` ProviderPreset | The template it is made from. |
| `kind` ProviderKind | How it logs people in. |
| `choices` ProviderChoices, required | Whom it lets in, and as what. |
| `issuer` string | Exactly as the provider’s tokens say it (`iss`). HTTPS, and not an address on the server’s own machine or a private network. Presets fill it in. |
| `jwks_uri` string | Where its signing keys are, when not found by discovery. HTTPS likewise. |
| `client_id` string | The client id the church registered (OIDC). |
| `client_secret_ref` string | Leave it empty. A secret is always refused. |
| `audiences` list of string | The audiences a token must name (`aud`). |
| `authorized_parties` list of string | The origins a token’s `azp` may name (Clerk). |
| `project_id` string | Firebase: the project id. |
| `project_url` string | Supabase: the project address. Clerk: the Frontend API address. |
| `firebase_api_key` string | Firebase: its web API key, which is public. Needed to offer it on the page on the phone. |
| `firebase_auth_domain` string | Firebase: its auth domain, with that key. |
| `trust_email` bool | Treat the provider’s emails as confirmed even when its tokens do not say so (Supabase). |
| `client_secret_name` string | The name of the church’s secret that it uses. Only for OpenID Connect, and only for the issuer the secret was registered for. Empty: no secret, with PKCE alone. |

### Provider

A provider as it is kept.

| Field | What it is |
|---|---|
| `provider_id` string | The provider’s id. |
| `kind` ProviderKind | What kind it is. |
| `preset` ProviderPreset | The template it was made from. |
| `choices` ProviderChoices | Whom it lets in, and as what. |
| `issuer` string | Who its tokens are from. |
| `jwks_uri` string | Where its signing keys are. |
| `client_id` string | The client id the church registered there. |
| `has_client_secret` bool | Whether it has a client secret. Where the secret is kept is never said. |
| `audiences` list of string | The audiences a token must name. |
| `authorized_parties` list of string | The origins a token’s `azp` may name. |
| `trust_email` bool | Whether its email addresses count as confirmed even when it doesn’t say so. |
| `link_by_email` bool | Whether a confirmed address that matches an account logs in to that account. Always false for one added here. |
| `auto_provision` bool | Whether someone new gets an account when they first log in. |
| `enabled` bool | Whether it is on. |
| `version` string | What an Update names as `expected_version`. |
| `client_secret_name` string | The name of the secret it uses. Empty when it has none, or one without a name. |

### ProviderPreset

The template a provider is made from.

| Value | What it means |
|---|---|
| `PROVIDER_PRESET_UNSPECIFIED` 0 | Not set: generic. |
| `PROVIDER_PRESET_GENERIC` 1 | Any provider. |
| `PROVIDER_PRESET_FIREBASE` 2 | Firebase Authentication. |
| `PROVIDER_PRESET_SUPABASE` 3 | Supabase Auth. |
| `PROVIDER_PRESET_CLERK` 4 | Clerk. |

### ProviderKind

How a provider logs people in.

| Value | What it means |
|---|---|
| `PROVIDER_KIND_UNSPECIFIED` 0 | Not set: the preset chooses, and the generic preset means OIDC. |
| `PROVIDER_KIND_OIDC` 1 | An OpenID Connect provider that the page on the phone sends people to. |
| `PROVIDER_KIND_JWT` 2 | An app’s own tokens, exchanged for Lumora’s ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)). |

### ProviderChoices

Who a provider lets in, and as what.

| Field | What it is |
|---|---|
| `display_name` string, required | What its button says: “Harbor Light Google”. 1 to 80 characters, on one line. |
| `allowed_domains` list of string | Only confirmed addresses at these email domains may log in. Empty: any. |
| `role_mappings` map of Role | A provider group and the role it gives. |
| `default_role` Role | The role someone gets when they first log in and no group gives one. Not set: only members, and people whose groups give a role, get in. |
| `on_phone_page` bool | Whether it is offered on the page that logs a TV in from a phone. Only for OpenID Connect, or Firebase with its web API key. |

### Role

What someone may do at a church.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Not set. |
| `ROLE_OWNER` 1 | Everything, and chooses the other owners. |
| `ROLE_ADMINISTRATOR` 2 | Runs the church: people, campuses, logging in and stream keys. Also everything the roles below do. |
| `ROLE_MEDIA_MANAGER` 3 | Looks after messages, series and services. |
| `ROLE_PRODUCER` 4 | Schedules, starts and ends services. |
| `ROLE_OPERATOR` 5 | Starts and ends services on the day. |
| `ROLE_PUBLISHER` 6 | Publishes messages, and takes them down. |
| `ROLE_VIEWER` 7 | Logs in to watch. Enough for someone with no work here. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/provider.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c419a",
  "church_id": "harbor-light",
  "provider_id": "google",
  "spec": {
    "kind": "PROVIDER_KIND_OIDC",
    "issuer": "https://accounts.google.com",
    "client_id": "1234-harborlight.apps.googleusercontent.com",
    "client_secret_name": "google",
    "choices": {
      "display_name": "Harbor Light Google",
      "allowed_domains": [
        "harborlight.example"
      ],
      "default_role": "ROLE_VIEWER",
      "on_phone_page": true
    }
  }
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ProviderService/Add
```

Proto:

```
message AddProviderRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string provider_id = 3;
  ProviderSpec spec = 4;
}

message AddProviderResponse {
  Provider provider = 1;
}
```
