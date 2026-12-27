# ProviderService.Update

Replaces whom a provider lets in and as what, and turns it on or off.

`gRPC lumora.platform.v1.ProviderService/Update`

Owner or administrator · One request, one reply

**Send all of them.** What you send replaces what was there. Read it, change what you want, and send everything back.

**Owners and owners.** Only an owner may let a provider give the owner role, or change one that does.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `provider_id` string, required | The provider’s id. |
| `expected_version` string, required | The `version` you read. |
| `choices` ProviderChoices, required | All of them: what you read, changed. |
| `enabled` bool | Whether it is on. |
| `client_secret_name` string, one of these | The secret it uses from now on. Empty: none. Leave it out to keep the one it has. |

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
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `VERSION_MOVED` ABORTED | Someone changed it since you read it. Read it again. |
| `CHURCH_SUSPENDED` FAILED_PRECONDITION | The church is suspended, and can’t do this now. |
| `NO_WAY_TO_SIGN_IN` FAILED_PRECONDITION | It would leave no owner a way in. An owner must first log in through a provider that stays on, or turn passwords on again. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### ProviderChoices

Who a provider lets in, and as what.

| Field | What it is |
|---|---|
| `display_name` string, required | What its button says: “Harbor Light Google”. 1 to 80 characters, on one line. |
| `allowed_domains` list of string | Only confirmed addresses at these email domains may log in. Empty: any. |
| `role_mappings` map of Role | A provider group and the role it gives. |
| `default_role` Role | The role someone gets when they first log in and no group gives one. Not set: only members, and people whose groups give a role, get in. |
| `on_phone_page` bool | Whether it is offered on the page that logs a TV in from a phone. Only for OpenID Connect, or Firebase with its web API key. |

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

### ProviderKind

How a provider logs people in.

| Value | What it means |
|---|---|
| `PROVIDER_KIND_UNSPECIFIED` 0 | Not set: the preset chooses, and the generic preset means OIDC. |
| `PROVIDER_KIND_OIDC` 1 | An OpenID Connect provider that the page on the phone sends people to. |
| `PROVIDER_KIND_JWT` 2 | An app’s own tokens, exchanged for Lumora’s ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)). |

### ProviderPreset

The template a provider is made from.

| Value | What it means |
|---|---|
| `PROVIDER_PRESET_UNSPECIFIED` 0 | Not set: generic. |
| `PROVIDER_PRESET_GENERIC` 1 | Any provider. |
| `PROVIDER_PRESET_FIREBASE` 2 | Firebase Authentication. |
| `PROVIDER_PRESET_SUPABASE` 3 | Supabase Auth. |
| `PROVIDER_PRESET_CLERK` 4 | Clerk. |

Proto:

```
message UpdateProviderRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string provider_id = 3;
  string expected_version = 4;
  ProviderChoices choices = 5;
  bool enabled = 6;
  optional string client_secret_name = 7;
}

message UpdateProviderResponse {
  Provider provider = 1;
}
```
