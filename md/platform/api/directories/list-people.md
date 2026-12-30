# DirectoryService.ListPeople

Lists the people a directory has named, and what each is at the church.

`gRPC lumora.platform.v1.DirectoryService/ListPeople`

Owner or administrator · One request, one reply

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `directory_id` string, required | The directory’s id. |
| `page_size` int32 | At most 200; 50 when 0. |
| `page_token` string | `next_page_token` of the page before; empty for the first. |
| `page` int32 | Which page, counted from 1, in place of `page_token`: the last one, if there are fewer. The answer then says how many there are. 0: by `page_token`. |

## Reply

| Field | What it is |
|---|---|
| `people` list of DirectoryPerson | The people, by the name they have there. |
| `next_page_token` string | Empty when there are no more. |
| `total` int32, one of these | How many people it names. Set only when the request names a `page`. |
| `page` int32 | Which page this is. 0 when the request named none. |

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

### DirectoryPerson

Someone a directory named.

| Field | What it is |
|---|---|
| `person_id` string | Their id in this directory’s list. |
| `user_name` string | As the directory has them. |
| `name` string | Their name there. |
| `email` string | Their address there. |
| `state` DirectoryPersonState | What they are at the church. |
| `user_id` string | Who they are in the church. Empty for someone who is not a member. |
| `unmatched_user_ids` list of string | Members whose account has this address and who haven’t confirmed it. They may be this person, but aren’t taken to be: when the directory turns this person off, they stay. They confirm it from “Your account”. If they have left, [remove them](/platform/api/people/remove) yourself. |

### DirectoryPersonState

What someone a directory named is at the church.

| Value | What it means |
|---|---|
| `DIRECTORY_PERSON_STATE_UNSPECIFIED` 0 |  |
| `DIRECTORY_PERSON_STATE_MEMBER` 1 | A member. |
| `DIRECTORY_PERSON_STATE_INVITED` 2 | Asked to join, and has not answered. |
| `DIRECTORY_PERSON_STATE_OUTSIDE` 3 | On in the directory and neither: the invitation ran out or was withdrawn, or they were taken out of the church here. Invite them again. |
| `DIRECTORY_PERSON_STATE_OFF` 4 | Turned off in the directory. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/directory.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "directory_id": "0199f3c0-4d50-7f60-8f41-8192a3b4c501"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.DirectoryService/ListPeople
```

Proto:

```
message ListDirectoryPeopleRequest {
  string church_id = 1;
  string directory_id = 2;
  int32 page_size = 3;
  string page_token = 4;
  int32 page = 5;
}

message ListDirectoryPeopleResponse {
  repeated DirectoryPerson people = 1;
  string next_page_token = 2;
  optional int32 total = 3;
  int32 page = 4;
}
```

Reply:

```
{
  "people": [
    {
      "person_id": "0199f3cc-7080-7293-8271-b4c5d6e7f801",
      "user_name": "owen@harborlight.example",
      "name": "Owen Tanaka",
      "email": "owen@harborlight.example",
      "state": "DIRECTORY_PERSON_STATE_INVITED"
    }
  ]
}
```
