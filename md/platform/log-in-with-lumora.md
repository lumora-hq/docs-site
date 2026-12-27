# Log in with Lumora

Let a church’s rota, wiki or your own app use the same login. Lumora is an OpenID Connect provider.

![The console’s Connected apps page: Church wiki and Volunteer rota, and beside them which group can open the wiki and what it is told](/shots/platform/apps.webp)

## Connect the app

An owner or administrator does this in the console, under Identity, or with [Add](/platform/api/apps/add). The server needs a public HTTPS address. An address on your own computer works for a try.

**Choose its kind**

An app that runs on a server keeps a secret, which is shown once. An app in a web page or on a phone can’t keep one, and uses PKCE instead.

**Give its redirect addresses**

Write them exactly as the app sends them. They must be HTTPS, or on the person’s own computer (`http://localhost`, `http://127.0.0.1`). A scheme of the app’s own, like `rota:`, isn’t taken.

**Choose what it is told, and who may open it**

It always learns an id for each person. Name, email address and groups are yours to allow. Set `needs_second_step` if a password alone isn’t enough for it. The console turns that on for you, and the API doesn’t. Then [give it to people or groups](/platform/api/apps/assign).

## Set up the app

Most apps ask for the issuer, the client id and the secret, and find the rest themselves:

```http
GET https://watch.harborlight.example/id/harbor-light/.well-known/openid-configuration
```

| | |
|---|---|
| Issuer | `https://watch.harborlight.example/id/harbor-light` |
| Authorization | `<issuer>/authorize` |
| Token | `<issuer>/token` |
| User info | `<issuer>/userinfo` |
| Keys | `<issuer>/keys` |
| Logging out | `<issuer>/logout` |

The client id is the app’s `app_id`. The issuer never changes once an app is connected.

## If you write the app

Use an OpenID Connect library, with the authorization code flow and PKCE. Send the browser here:

```
https://watch.harborlight.example/id/harbor-light/authorize
  ?response_type=code
  &client_id=<app_id>
  &redirect_uri=https://rota.harborlight.example/login/callback
  &scope=openid profile email
  &state=<random>&nonce=<random>
  &code_challenge=<S256 of your verifier>&code_challenge_method=S256
```

It comes back with `code`, your `state`, and `iss`. Exchange the code within a minute. It works once:

```bash
curl https://watch.harborlight.example/id/harbor-light/token \
  -u "$CLIENT_ID:$CLIENT_SECRET" \
  -d grant_type=authorization_code \
  -d code="$CODE" \
  -d redirect_uri=https://rota.harborlight.example/login/callback \
  -d code_verifier="$VERIFIER"
```

An app without a secret sends `client_id` in the form in place of `-u`. PKCE is `S256` only. It is required for an app without a secret, and good for any.

## What you get

| | Lasts | What it is for |
|---|---|---|
| ID token | 10 minutes | Says who logged in. Signed with RS256 |
| Access token | 15 minutes | Reads `userinfo`, and nothing else |
| Refresh token | As long as the login | Only with the scope `offline_access`. Each use gives a new one |

| Scope | Claims |
|---|---|
| `openid` | `sub`: the person’s id. It is the same at all of this church’s apps, and different at every other church |
| `profile` | `name` |
| `email` | `email` and `email_verified` |
| `groups` | `groups`: the names of the church’s groups they are in |

An app gets a claim only if it asks for the scope and the church allows it. The ID token also has `auth_time`, `amr`, `sid` and your `nonce`.

**Know people by sub**

An address can change, and may not be confirmed. If you match people by address, take only those with `email_verified`.

## When it doesn’t work

| Your app gets | It means |
|---|---|
| A page at Lumora, and nobody comes back | The client id or the redirect address isn’t one the church wrote down |
| `access_denied` | The person may not open this app |
| `login_required`, `interaction_required` | You sent `prompt=none`, and Lumora has to ask something |
| `invalid_client` from `token` | The secret is wrong, or the app is turned off |
| `invalid_grant` from `token` | The code was used, is too old, or the address or verifier doesn’t match |

## Logging out

- **From your app**: send the browser to `<issuer>/logout` with `id_token_hint` and a `post_logout_redirect_uri` the church wrote down.
- **From Lumora**: give the app’s back-channel logout address, and Lumora tells it when somebody’s login ends.

Lumora also has SAML, for apps that speak nothing else. It is off until it has had an outside security review.
