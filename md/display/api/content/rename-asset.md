# RenameAsset

Gives a picture or video another name.

`gRPC lumora.display.v1.ContentService/RenameAsset`

Editor or higher · One request, one reply

## Request

| Field | What it is |
|---|---|
| `id` string, required | The picture’s or video’s id. |
| `name` string, required | Its new name, at most 120 characters. |

## Reply

| Field | What it is |
|---|---|
| `id` string | Its id. Layouts use this. |
| `sha256` string | The SHA-256 of its bytes, in small hexadecimal letters. The file is read at `/assets/<sha256>`. |
| `name` string | What people call it. At first, the file’s name. |
| `mime` string | What kind of file it is, as the server found from its bytes. |
| `size_bytes` uint64 | How large it is. |
| `width` uint32 | In pixels. 0 where it isn’t known. |
| `height` uint32 | In pixels. 0 where it isn’t known. |
| `duration_ms` uint64 | A video’s length. 0 where it isn’t known. |
| `created_at` timestamp | When it was uploaded. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | The name is empty or longer than 120 characters. |
| `NOT_FOUND`  | There is no such thing here, or the id isn’t a UUID in small letters with its dashes. |

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  -d '{
  "id": "0193f0ae-93f5-7104-8e6b-1d2f4c7a9b51",
  "name": "The green in summer"
}' \
  127.0.0.1:8490 \
  lumora.display.v1.ContentService/RenameAsset
```

Proto:

```
message RenameAssetRequest {
  string id = 1;
  string name = 2;
}

message Asset {
  string id = 1;
  string sha256 = 2; // lower-case hex; also its address, /assets/<sha256>
  string name = 3;
  string mime = 4;
  uint64 size_bytes = 5;
  uint32 width = 6; // 0 where not known
  uint32 height = 7;
  uint64 duration_ms = 8; // of a video, 0 where not known
  google.protobuf.Timestamp created_at = 9;
}
```

Reply:

```
{
  "id": "0193f0ae-93f5-7104-8e6b-1d2f4c7a9b51",
  "sha256": "3f9a1c5e7b2d4860a1c3e5f708192a3b4c5d6e7f8091a2b3c4d5e6f708192a3b",
  "name": "The green in summer",
  "mime": "image/jpeg",
  "size_bytes": "482113",
  "width": 1920,
  "height": 1080,
  "created_at": "2026-12-29T16:12:00Z"
}
```
