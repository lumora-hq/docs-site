# BeginPairing

Asks to pair. Rate-limited per address.

`gRPC lumora.remote.v1.PairingService/BeginPairing`

No session needed · One request, one reply

## Request

| Field | What it is |
|---|---|
| `secret` string | The QR secret, or the 8-character code typed by hand. |
| `device_public_key` bytes | The device’s public key: an uncompressed P-256 point (65 bytes). |
| `device_name` string | Name the person gave the device, shown to the operator. |
| `platform` Platform | What kind of device it is. |
| `app_version` string | Version of the controller app. |
| `requested_role` Role | The role the person asks for. The operator may give a lower one. |

## Reply

| Field | What it is |
|---|---|
| `pairing_id` string | Identifies this request in [AwaitPairing](/present/api/pairing/await-pairing). |
| `fingerprint` string | The gateway’s fingerprint, for a device paired by hand to show as a verification number and then pin. |

## Errors

The reason is in the trailing metadata `lumora-remote-reason`. [All of them](/present/errors) are on one page.

| Reason | What to do |
|---|---|
| `pairing-expired` FAILED_PRECONDITION | The code was used, or its two minutes are over. Make a new one. |
| `rate-limited` RESOURCE_EXHAUSTED | Too many attempts from this address. Wait a minute. |
| `remote-disabled` FAILED_PRECONDITION | Remote control is switched off in Present. |

## Types

### Platform

What kind of device it is.

| Value | What it means |
|---|---|
| `PLATFORM_UNSPECIFIED` 0 | Not set. |
| `PLATFORM_IPHONE` 1 | iPhone. |
| `PLATFORM_IPAD` 2 | iPad. |
| `PLATFORM_ANDROID_PHONE` 3 | Android phone. |
| `PLATFORM_ANDROID_TABLET` 4 | Android tablet. |
| `PLATFORM_MAC` 5 | A Mac app, such as Lumora Live. |

### Role

What a device may do.

| Value | What it means |
|---|---|
| `ROLE_UNSPECIFIED` 0 | Not set. |
| `ROLE_VIEWER` 1 | See the current and next slide and the output’s health; no commands. |
| `ROLE_PRESENTER` 2 | Move through slides and control approved live content. |
| `ROLE_OPERATOR` 3 | Presenter, plus black, clear, freeze, media and output controls. |
| `ROLE_PRODUCER` 4 | Operator, plus changing the order of service and live content. |
| `ROLE_ADMINISTRATOR` 5 | Everything, including taking over the lease from another device. |

Swift:

```
import LumoraRemoteClient

let client = PairingClient(
  keys: KeychainDeviceKeyStore(),
  device: DeviceDescription(
    name: "Booth iPad", platform: .iPad, appVersion: "1.0")
)
let pending = try await client.begin(
  .invitation(PairingInvitation(uri: scanned)),
  requestedRole: .viewer
)
```

Kotlin:

```
import org.lumora.remote.client.*
import org.lumora.remote.client.model.*

pairing.pairWithQr(scanned, "Booth tablet", Role.VIEWER)
    .collect { progress -> show(progress) }
```

Proto:

```
message BeginPairingRequest {
  string secret = 1;
  bytes device_public_key = 2;
  string device_name = 3;
  Platform platform = 4;
  string app_version = 5;
  Role requested_role = 6;
}

message BeginPairingResponse {
  string pairing_id = 1;
  string fingerprint = 2;
}
```
