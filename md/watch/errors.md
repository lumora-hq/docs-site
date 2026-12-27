# Errors

What an error looks like, and what each code means.

An error is JSON with an HTTP status. `code` is for your program, and `message` is for a person:

```json
{
  "error": {
    "code": "not_found",
    "message": "No such media item."
  }
}
```

| Code | Status | What it means |
|---|---|---|
| `bad_request` | 400 | Something you sent isn’t as it should be. |
| `unauthorized` | 401 | The token is missing, unknown or has ended. Log in again. |
| `forbidden` | 403 | This person’s role doesn’t allow it. |
| `second_step_required` | 403 | Their role does, once they pass [a second step](/watch/api/login/pass-second-step). |
| `second_step_refused` | 403 | The code they gave for it was wrong. |
| `campus_limited` | 403 | Their role is for some campuses, and this belongs to others too. |
| `church_suspended` | 403 | The church is suspended, and can’t do this now. |
| `passwords_off` | 403 | This church doesn’t log in with passwords. |
| `not_found` | 404 | There is no such thing, or it isn’t for this person to know of. |
| `conflict` | 409 | It can’t be done in the state things are in. |
| `version_moved` | 409 | Someone changed it since you read it. Read it again. |
| `deleted` | 409 | The message is deleted, and can still be brought back. |
| `gone` | 410 | It was there, and has ended. |
| `too_large` | 413 | It is bigger than this call takes. |
| `unsupported_media_type` | 415 | The `Content-Type` isn’t one this call takes. |
| `rejected` | 422 | It was read, and can’t be used. |
| `locked` | 423 | Another request is busy with it. |
| `too_many_requests` | 429 | Wait as long as `Retry-After` says. |
| `internal` | 500 | Something went wrong on the server. |

## Two exceptions

- **Logging in** follows the OAuth standards, so there `error` is a word and not an object. The page of each call shows it.
- **A body the server can’t read at all**, such as broken JSON, gets a plain sentence with `400`, `415` or `422`.
