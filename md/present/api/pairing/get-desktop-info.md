# GetDesktopInfo

Says who the desktop is and what it supports. It needs no session, so that a device can show what it is about to pair with.

`gRPC lumora.remote.v1.PairingService/GetDesktopInfo`

No session needed · One request, one reply

## Request

It has no fields.

## Reply

| Field | What it is |
|---|---|
| `desktop_id` string | Stable id of the desktop installation. |
| `desktop_name` string | Name shown to people, for example the church name and the computer’s. |
| `desktop_version` string | Version of the desktop app. |
| `api_version_min` uint32 | Major versions of the remote API the gateway speaks, lowest and highest (see “API versions” above). |
| `api_version_max` uint32 | The highest version of the API it speaks. |
| `capabilities` list of string | Features this desktop offers, for example “lease”, “thumbnails”, “service-plan-edit”, “timers”, “messages”, “media”, “notebook-help”. |
| `remote_enabled` bool | Whether remote control is switched on. When off, only this call answers. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |

Proto:

```
message GetDesktopInfoRequest {}

message GetDesktopInfoResponse {
  string desktop_id = 1;
  string desktop_name = 2;
  string desktop_version = 3;
  uint32 api_version_min = 4;
  uint32 api_version_max = 5;
  repeated string capabilities = 6;
  bool remote_enabled = 7;
}
```
