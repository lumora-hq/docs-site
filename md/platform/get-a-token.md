# Get a token

A token is for one person at one church. There are two ways to one.

## For a script

Whoever runs the server makes one there:

```bash
docker compose exec server lumora-admin token \
  --church harbor-light --email amara@harborlight.example \
  --days 30 --client "Sunday schedule"
```

It prints the token. It works for 30 days unless `--days` says otherwise, and that person’s staff roles count from the start. `--client` is the name it has in the list of their logins.

Make it for someone whose roles are just enough for the script. For a schedule, that is a producer.

## For an app

[Log in with an email and password](/watch/api/login/log-in-with-password), where the church allows it. The answer’s token lasts 180 days. Staff roles don’t count with it until the person [passes a second step](/watch/api/login/pass-second-step), or gives a code while logging in.

## Look after it

- Keep it out of your code. The examples read it from `LUMORA_TOKEN`.
- [List someone’s logins](/platform/api/people/list-sessions) to see what is in use, and [end one](/platform/api/people/end-session) that isn’t needed. It stops working at once.
- A token stops when its person leaves the church.

**It isn’t for other apps**

A token for Lumora’s APIs can do whatever its person can. To let people log in to another app, use [OpenID Connect](/platform/log-in-with-lumora). What that app gets can’t call these APIs.
