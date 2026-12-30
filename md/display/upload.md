# Upload pictures and videos

Files go by plain HTTP. Send one, and use the id you get back in a layout.

## In the Mac app

Drop files on the **Assets** page, or press **Add**. They are ready to use in a layout.

## Send a file from a script

The body is the file itself. Its name goes in the address. You need an editor’s log-in, with the same `cookie` and `origin` as [every other call](/display/use-the-api#make-your-first-call).

```bash
curl -X POST -T picnic.jpg \
  -H "cookie: lumora_display=$SESSION" \
  -H "origin: http://127.0.0.1:8490" \
  "http://127.0.0.1:8490/assets?name=picnic.jpg"
```

The answer is the new asset:

```json
{
  "id": "0193f0ae-93f5-7104-8e6b-1d2f4c7a9b51",
  "sha256": "3f9a1c5e7b2d4860a1c3e5f708192a3b4c5d6e7f8091a2b3c4d5e6f708192a3b",
  "name": "picnic.jpg",
  "mime": "image/jpeg",
  "sizeBytes": "482113",
  "width": 1920,
  "height": 1080,
  "durationMs": "0",
  "createdAt": "2026-12-29T16:12:00Z"
}
```

Put its `id` in a layout’s picture or video as `asset_id`, with [SaveLayout](/display/api/content/save-layout). If you send a file that is already there, you get the one that exists.

## What it takes

| Kind | Formats |
|---|---|
| Pictures | JPEG, PNG, WebP, GIF |
| Videos | MP4 with H.264, WebM |

- The largest file is 2 GiB, unless the server was started with another limit.
- The server looks at the bytes, not at the file’s name. It doesn’t convert anything.
- A picture may have at most 16,384 pixels on a side and 64 million in all.
- The size and length of a WebM video aren’t read, so they are 0.
- Videos on screens are always silent.

## Read a file

A file’s address is `/assets/` and its `sha256`. The same address always has the same bytes, so you can keep them for good. It answers `Range` with one range.

```bash
curl -H "cookie: lumora_display=$SESSION" -o picnic.jpg \
  http://127.0.0.1:8490/assets/3f9a1c5e7b2d4860a1c3e5f708192a3b4c5d6e7f8091a2b3c4d5e6f708192a3b
```

A player sends its token instead, and gets only the files that its own content names.

## When it is refused

The answer is `{"message": "…"}`, in words for people. [Errors](/display/errors#uploads-and-files) lists the statuses.
