# ListAssets

Lists the pictures and videos, newest first. To add one, [upload it](/display/upload).

`gRPC lumora.display.v1.ContentService/ListAssets`

Anyone logged in · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `assets` list of Asset | All of them, newest first. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | The `origin` header is missing or another address’s. |

## Types

### Asset

A picture or a video.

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

grpcurl:

```
grpcurl -plaintext \
  -import-path proto -proto lumora/display/v1/admin.proto \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  127.0.0.1:8490 \
  lumora.display.v1.ContentService/ListAssets
```

Proto:

```
message ListAssetsRequest {}

message ListAssetsResponse { repeated Asset assets = 1; }
```

Reply:

```
{
  "assets": [
    {
      "id": "0193f0ae-93f5-7104-8e6b-1d2f4c7a9b51",
      "sha256": "3f9a1c5e7b2d4860a1c3e5f708192a3b4c5d6e7f8091a2b3c4d5e6f708192a3b",
      "name": "picnic.jpg",
      "mime": "image/jpeg",
      "size_bytes": "482113",
      "width": 1920,
      "height": 1080,
      "created_at": "2026-12-29T16:12:00Z"
    }
  ]
}
```
