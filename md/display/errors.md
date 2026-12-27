# Errors

What the server says when it refuses a call or a file, and the limits it keeps to.

A refused call has a gRPC status and a message. The message is written for people and can change, so show it, but decide by the status.

| Status | What it means | What to do |
|---|---|---|
| `UNAUTHENTICATED` | Nobody is logged in, or the log-in or token has ended | Log in again, or open a new session |
| `PERMISSION_DENIED` | The role is too low, or `origin` is missing or another address’s | Use an account that may do it, and send the server’s own address as `origin` |
| `INVALID_ARGUMENT` | Something in the request can’t be right | Read the message. It names up to three things |
| `NOT_FOUND` | There is no such thing, or the id isn’t written as the server writes it | Read the list again |
| `ALREADY_EXISTS` | There is an account with this email | Use another, or reset that one |
| `ABORTED` | Someone changed it since you read it | Read it again and make your change there |
| `FAILED_PRECONDITION` | It can’t be done as things are, such as deleting what is in use | Read the message. It says what is in the way |
| `RESOURCE_EXHAUSTED` | Too many tries, or the server’s disk is full | Wait 15 minutes, or make room |
| `UNAVAILABLE` | The server is busy or stopping | Try again after a pause |
| `UNIMPLEMENTED` | This server doesn’t know the call | It may be an older version |
| `INTERNAL` | Something went wrong in the server | Its log says what |

One status carries more. For a screen that was removed, `PERMISSION_DENIED` comes with the metadata `lumora-reason: device-revoked`. [Write a player](/display/write-a-player#when-you-are-removed) says what to do then.

[PublishLayout](/display/api/display/publish-layout) is different: what stops it comes in the reply, as `issues`. [Make and publish](/display/publish#what-the-checks-say) lists the codes.

## Uploads and files

Plain HTTP answers with a status and `{"message": "…"}`.

| Status | What it means |
|---|---|
| `400` | The file isn’t of a kind that screens can show, or is damaged |
| `401` | Nobody is logged in, or the token has ended |
| `403` | The role is too low, or `origin` is missing or another address’s |
| `404` | There is no such file, or this screen’s content doesn’t name it |
| `408` | Nothing came for 60 seconds |
| `413` | The file is too large |
| `416` | The range isn’t in the file |
| `503` | The server is busy. Try again |
| `507` | There is no room left |

## Limits

| What | Limit |
|---|---|
| Logging in | 10 tries in 15 minutes for one email from one address, 50 from one address, 100 for one email |
| Setting up, changing a password, asking for a recovery code | 10 tries in 15 minutes |
| Using a code to set a password | 20 tries in 15 minutes from one address |
| Wrong codes when adding a screen | 20 in 15 minutes for one account |
| Beginning an enrolment | 60 in 15 minutes from one address, and 200 waiting at once |
| Parts in a layout | 60 |
| Layouts in a playlist | 200 |
| Rules for following a service | 40 for a group |
| A name | 120 characters |
