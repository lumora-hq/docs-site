# ProvisioningService.Set

Has Lumora make and close accounts in an app, by SCIM 2.0, for everyone who may open it. Or changes how.

`gRPC lumora.platform.v1.ProvisioningService/Set`

Owner or administrator · One request, one reply

**The app’s token.** It isn’t taken over the network. Whoever runs the server registers it for exactly this `base_url`, and you give its name.

**Send all of them.** What you send replaces what was there. Read it, change what you want, and send everything back.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id. |
| `app_id` string, required | The app’s id. |
| `expected_version` string | The `version` you read. Empty to turn it on for an app that has none. |
| `choices` ProvisioningChoices, required | What you choose for it. |

## Reply

| Field | What it is |
|---|---|
| `provisioning` Provisioning | How it stands, as it is now. |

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
| `RATE_LIMITED` RESOURCE_EXHAUSTED | 60 an hour. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### ProvisioningChoices

What a church chooses for an app.

| Field | What it is |
|---|---|
| `base_url` string | The app’s SCIM address, as the app says: “https://rota.example.org/scim/v2”. HTTPS, and not of a private network. |
| `token_secret_name` string | The name of the church’s secret that holds the token the app gave out. |
| `when_leaving` WhenLeaving | What becomes of the account of someone who may no longer open the app. |
| `enabled` bool | Off: nothing is sent, and nobody’s account there is closed. |

### Provisioning

How it stands with one app.

| Field | What it is |
|---|---|
| `app_id` string | The app’s id. |
| `app_name` string | The app’s name. |
| `choices` ProvisioningChoices | What the church chose for it. |
| `version` string | What Set names as `expected_version`. |
| `created_at` timestamp | When it was made. |
| `finished_at` timestamp | When everything was last gone through to the end. |
| `problem` string | Why nothing can be sent: the app cannot be reached, or refuses the token. Empty when there is no such problem. |
| `problem_at` timestamp | When that was. |
| `people` int32 | How many people have an open account there. |
| `failures` int32 | How many people and groups wait to be tried again. |

### WhenLeaving

What becomes of the account, in the app, of someone who may not open it any more.

| Value | What it means |
|---|---|
| `WHEN_LEAVING_UNSPECIFIED` 0 | Not set: it is deactivated. |
| `WHEN_LEAVING_DEACTIVATE` 1 | It is turned off and keeps what is in it. |
| `WHEN_LEAVING_DELETE` 2 | It is deleted. But someone whose Lumora account is only turned off is turned off there too: they may be back. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/provisioning.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "idempotency_key": "6f1d0c1e-5b7a-4c1e-9a53-0d2f1b7c424a",
  "church_id": "harbor-light",
  "app_id": "0199f3b8-2b30-7a4d-8e21-6f7081920a01",
  "choices": {
    "base_url": "https://rota.harborlight.example/scim/v2",
    "token_secret_name": "rota-scim",
    "when_leaving": "WHEN_LEAVING_DEACTIVATE",
    "enabled": true
  }
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ProvisioningService/Set
```

Proto:

```
message SetProvisioningRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string app_id = 3;
  string expected_version = 4;
  ProvisioningChoices choices = 5;
}

message SetProvisioningResponse {
  Provisioning provisioning = 1;
}
```
