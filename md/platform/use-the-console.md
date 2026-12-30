# Use the web console

Where things are, how to find them in a long list, and an address for each church.

The console is where a church’s staff work. Each person sees what their role allows.

| | What is there |
|---|---|
| **Services** | The schedule |
| **Plans** | [What happens in each service](/platform/plan-a-service) |
| **Media** | Messages, their recordings, [captions and drafts](/platform/ai), and [sermon pages](/watch/sermon-pages) |
| **People** | [Staff, members, groups and invitations](/platform/invite-people) |
| **Campuses** | Where the church meets |
| **Identity** | How people log in, [connected apps](/platform/log-in-with-lumora) and [directories](/platform/connect-a-directory) |
| **Stream keys** | What Lumora Live streams with |
| **Settings** | The church’s details, [exports](/platform/take-a-copy), who changed what, and stopping or deleting the church |

## Find something

![The Media page with Filter open: Campus, Series and Speaker. Beside it are a search field and the order, Newest first.](/shots/platform/console.webp)

Above a list are a search field, **Filter** and the order. A list that is still short may have none of them. A long list comes in pages, and the filters look through all of it, not only the page you see.

What you chose is in the page’s address. Send someone the link, or keep it, and it gives the same list.

Choose something in a list, and its details slide in beside it. The list stays where it was, on the same page and with the same filters.

## See who changed what

**Settings › Changes** has everything that staff, stream keys and directories changed, 50 to a page. Choose a person, a part of the church, or some days. A script can [ask for the same](/platform/api/changes/list-changes).

## An address for each church

On a server with many churches, each console can have an address of its own, such as `https://harbor-light.lumora.example`. The first word is the church’s id. For one church you don’t need it, and it is off unless whoever runs the server sets it up.

Do it in this order, because the last step sends people to the new addresses at once.

**Add the name**

In your domain’s DNS, add a wildcard record, `*.lumora.example`, that leads to the server. A name with a record of its own, such as `docs.lumora.example`, goes on as before.

**Get a certificate for it**

It has to be a wildcard certificate, for `*.lumora.example`. Let’s Encrypt gives one only through a DNS challenge, so your proxy needs a token from your DNS provider.

**Lead it to the console**

With Caddy, and its module for your DNS provider:

```
*.lumora.example {
    tls {
        dns <provider> {env.DNS_API_TOKEN}
    }
    reverse_proxy 127.0.0.1:8481
}
```

Another proxy must pass `Host` on as it came. The church is read from it.

**Check it**

```bash
curl -sI https://harbor-light.lumora.example/signed-out
```

It should answer `200`.

**Turn it on**

In `.env`, with `{church}` written just like that:

```bash
LUMORA_PUBLIC_URL=https://account.lumora.example
LUMORA_CONSOLE_URL=https://console.lumora.example
LUMORA_CHURCH_CONSOLE_URL=https://{church}.lumora.example
```

Then `docker compose up -d`.

- **All of them must be HTTPS.** If one can’t work, the server doesn’t start, and `docker compose logs server console` says why.
- **People still log in at the one address**, `LUMORA_PUBLIC_URL`. Passkeys, connected apps and the other Lumora apps go on as before.
- **Older links go on working.** They lead to the church’s own address.
- **A new church has its address at once.**

**Not tried on the internet yet**

This has run on one computer, with addresses such as `near.localhost`. It has not been tried with a real domain and certificate.
