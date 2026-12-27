# ChurchService.Create

Makes a church, and makes you its owner.

`gRPC lumora.platform.v1.ChurchService/Create`

Anyone with an account · One request, one reply

**Off on most servers.** A server creates churches this way only if whoever runs it turned that on. Otherwise they do it with `lumora-admin church create`.

**Their own login.** The token must come from logging in with the account’s own password or passkey, not from a TV or from a church’s own provider. The account’s email address must be [confirmed](/platform/api/people/send-email-verification).

## Request

| Field | What it is |
|---|---|
| `idempotency_key` string, required | Your own id for this one change, such as a UUID. A retry with the same key changes nothing twice. |
| `church_id` string, required | The church’s id for good: 3 to 40 lower-case letters, digits and single hyphens, starting with a letter and not ending with a hyphen. |
| `name` string, required | 1 to 120 characters, on one line. |
| `time_zone` string, required | An IANA name, such as `America/New_York`. |
| `contact_email` string | Where the church is reached about its server. |
| `contact_phone` string | A phone number for the same. |

## Reply

| Field | What it is |
|---|---|
| `church` Church | The church, as it is now. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `REGISTRATION_OFF` PERMISSION_DENIED | This server doesn’t create churches over the network. |
| `OWN_SIGN_IN_REQUIRED` PERMISSION_DENIED | Log in with the account’s own password or passkey. |
| `EMAIL_NOT_VERIFIED` FAILED_PRECONDITION | The account’s email address isn’t confirmed yet. |
| `OWNS_SUSPENDED_CHURCH` FAILED_PRECONDITION | The account owns a church that whoever runs the server suspended. |
| `REGISTRATIONS_FULL` RESOURCE_EXHAUSTED | The server has made as many churches as it makes in a day. Try tomorrow. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `ALREADY_EXISTS` ALREADY_EXISTS | The id is a church’s, or once was. |
| `IDEMPOTENCY_KEY_REUSED` ALREADY_EXISTS | The key was used before, with other fields. Make a new one for each change. |
| `RATE_LIMITED` RESOURCE_EXHAUSTED | Too many tries, or three churches made by this account in a year. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

## Types

### Church

A church, as those who run it see it.

| Field | What it is |
|---|---|
| `church_id` string | Its id, which never changes. It is in its addresses. |
| `name` string | Its name. |
| `time_zone` string | An IANA time zone name: “America/New_York”. |
| `contact_email` string | Where the church is reached about its server. May be empty. |
| `contact_phone` string | A phone number for the same. May be empty. |
| `status` ChurchStatus | Whether it is at work. |
| `version` string | What an Update names as `expected_version`. |
| `created_at` timestamp | When it was made. |
| `deletion_requested_at` timestamp | When the church’s deletion was asked for, if it has been. |
| `deletes_at` timestamp | When it will be deleted, unless that is called off. |
| `suspended_by` SuspendedBy | Who suspended it, if it is suspended. |

### ChurchStatus

Whether a church is at work.

| Value | What it means |
|---|---|
| `CHURCH_STATUS_UNSPECIFIED` 0 | Not set. |
| `CHURCH_STATUS_ACTIVE` 1 | At work. |
| `CHURCH_STATUS_SUSPENDED` 2 | Suspended. |

### SuspendedBy

Who suspended a church, and so who may turn it on again.

| Value | What it means |
|---|---|
| `SUSPENDED_BY_UNSPECIFIED` 0 | Not set: the church is not suspended. |
| `SUSPENDED_BY_OWNER` 1 | An owner of the church. An owner turns it on again (Resume). |
| `SUSPENDED_BY_OPERATOR` 2 | Whoever runs the server. Only they turn it on again. |

Proto:

```
message CreateChurchRequest {
  string idempotency_key = 1;
  string church_id = 2;
  string name = 3;
  string time_zone = 4;
  string contact_email = 5;
  string contact_phone = 6;
}

message CreateChurchResponse {
  Church church = 1;
}
```
