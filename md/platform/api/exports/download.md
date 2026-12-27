# ExportService.Download

Gives a link to a finished export’s files. Ask again whenever you need a new one: a download that broke off goes on with it.

`gRPC lumora.platform.v1.ExportService/Download`

Owner · One request, one reply

**Keep the link secret.** Whoever has it can download the export, for 12 hours.

**A second step.** Staff roles count only after [a second step](/watch/api/login/pass-second-step) with this login, for 12 hours unless the server says otherwise. A token from `lumora-admin token` counts at once.

## Request

| Field | What it is |
|---|---|
| `church_id` string, required | The church’s id. |
| `export_id` string, required | The export’s id. |

## Reply

| Field | What it is |
|---|---|
| `base_path` string | Where the files are, from the server’s root, with a slash at its end: `exports/<token>/<church>/<export>/`. Each file’s path follows it: `archive.zip`, `manifest.json`, and the `path` of each file the manifest says is `apart`. Byte ranges are answered. Whoever has this can download the export: keep it secret. |
| `base_url` string | The same, with the server’s address in front. Empty if the server doesn’t know its public address. |
| `expires_at` timestamp | When the links stop working. |

## Errors

Every error has a gRPC code and a reason. Where the code is `FAILED_PRECONDITION`, some names below are kinds and not reasons. [Errors](/platform/errors) says where to read each.

| Reason | What to do |
|---|---|
| `SIGN_IN_REFUSED` UNAUTHENTICATED | There is no token, or it is unknown, has ended, or is for another church. |
| `ROLE_REQUIRED` PERMISSION_DENIED | Their role doesn’t allow it. |
| `SECOND_STEP_REQUIRED` PERMISSION_DENIED | Their role allows it, once they pass a second step. |
| `NOT_FOUND` NOT_FOUND | There is no such church, or nothing with that id in it. |
| `INVALID_ARGUMENT` INVALID_ARGUMENT | A field is missing or isn’t as it should be. `BadRequest` names it. |
| `EXPORT_NOT_READY` FAILED_PRECONDITION | It isn’t finished, or is gone. |
| `UNAVAILABLE` UNAVAILABLE | The server can’t answer now. Try again in a moment. |

grpcurl:

```
grpcurl \
  -import-path proto -proto lumora/platform/v1/export.proto \
  -H "authorization: Bearer $LUMORA_TOKEN" \
  -d '{
  "church_id": "harbor-light",
  "export_id": "0199f3c4-5e60-7071-9051-92a3b4c5d601"
}' \
  watch.harborlight.example:443 \
  lumora.platform.v1.ExportService/Download
```

Proto:

```
message DownloadExportRequest {
  string church_id = 1;
  string export_id = 2;
}

message DownloadExportResponse {
  string base_path = 1;
  string base_url = 2;
  google.protobuf.Timestamp expires_at = 3;
}
```

Reply:

```
{
  "base_path": "exports/…/harbor-light/0199f3c4-5e60-7071-9051-92a3b4c5d601/",
  "base_url": "https://watch.harborlight.example/exports/…/harbor-light/0199f3c4-5e60-7071-9051-92a3b4c5d601/",
  "expires_at": "2026-12-28T08:31:30Z"
}
```
