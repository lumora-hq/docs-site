# Take a copy

An export has all that is the church’s own, in files anyone can read.

![The console’s Exports page with one export, ready until 5 January 2027](/shots/platform/exports.webp)

Only an owner may make one, since it has everyone’s names and addresses. The church’s owners and administrators are told by email.

## Do it

**Ask for it**

[Request](/platform/api/exports/request) answers at once with an `export_id`. What people watched is left out unless you set `include_watch_history`.

**Wait until it is ready**

[Ask how far it has got](/platform/api/exports/get) every few seconds, until `state` is `EXPORT_STATE_READY`. If it is `EXPORT_STATE_FAILED`, `error` says why.

**Get the links**

[Download](/platform/api/exports/download) answers with a `base_url` that works for 12 hours. Anyone who has it can download the export, so keep it secret.

**Fetch the files**

The archive has the settings, the data, captions and pictures. Recordings come one by one, each to the place the manifest names. With `BASE` set to the `base_url`, which ends in a slash:

```bash
curl -fO "${BASE}archive.zip" && unzip archive.zip
curl -fO "${BASE}manifest.json"
jq -r '.files[] | select(.apart) | .path' manifest.json |
while read -r file; do
  curl -f --create-dirs -o "$file" "${BASE}$file"
done
```

**Check them**

```bash
shasum -a 256 -c checksums.sha256
```

## What is in it

| | |
|---|---|
| `README.txt` | What this is, for a person |
| `manifest.json` | Every file with its size and checksum, what couldn’t be had, and what was left out |
| `configuration/` | How the church is set up, as YAML |
| `data/` | People, messages, services, plans and the rest, as JSON |
| `media/` | Recordings, captions, pictures and sermon pages |

It has no password, no token and no stream key.

**It isn’t a backup**

Nothing reads an export back in yet. To be able to put a server back as it was, back up [its volumes](/platform/run-it).

## Good to know

A church keeps two exports at a time. Each goes away after seven days, or when you [delete it](/platform/api/exports/delete). A suspended church can still make one.
