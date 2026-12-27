# SaveBrand

Changes the church’s name, colours, fonts and logo. The last one saved holds.

`gRPC lumora.display.v1.ContentService/SaveBrand`

Editor or higher · One request, one reply

**Nothing on a screen changes yet.** Screens show what was published. Call [PublishLayout](/display/api/display/publish-layout) when it is ready.

## Request

| Field | What it is |
|---|---|
| `brand` Brand, required | The whole look. It replaces the one there is. |

## Reply

| Field | What it is |
|---|---|
| `church_name` string | The church’s name. |
| `background` string | Behind everything. All colours are written as `#rrggbb`. |
| `surface` string | Behind a part that should stand out. |
| `text` string | Words. |
| `muted` string | Words that matter less. |
| `accent` string | What should catch the eye. |
| `on_accent` string | Words on the accent colour. |
| `heading_font` FontFamily | For names and headings. |
| `body_font` FontFamily | For everything else. |
| `logo_asset_id` string | The id of a picture. Empty: no logo. |

## Errors

The gRPC status says what kind of refusal it is, and the message says why, in words for people. Any call may also meet `UNAVAILABLE`, when the server is busy. [Errors](/display/errors) has the whole list.

| Reason | What to do |
|---|---|
| `UNAUTHENTICATED`  | You aren’t logged in, or the log-in has ended. Call [LogIn](/display/api/account/log-in). |
| `PERMISSION_DENIED`  | Your role is too low, or the `origin` header is missing or another address’s. |
| `INVALID_ARGUMENT`  | A colour isn’t written as `#rrggbb`, or the logo isn’t a picture here. |

## Types

### Brand

The church’s look. Layouts name colours by what they are for, so a change here reaches all of them.

| Field | What it is |
|---|---|
| `church_name` string | The church’s name. |
| `background` string | Behind everything. All colours are written as `#rrggbb`. |
| `surface` string | Behind a part that should stand out. |
| `text` string | Words. |
| `muted` string | Words that matter less. |
| `accent` string | What should catch the eye. |
| `on_accent` string | Words on the accent colour. |
| `heading_font` FontFamily | For names and headings. |
| `body_font` FontFamily | For everything else. |
| `logo_asset_id` string | The id of a picture. Empty: no logo. |

### FontFamily

The kinds of letters. They are part of the player, so a screen without a network has them too.

| Value | What it means |
|---|---|
| `FONT_FAMILY_UNSPECIFIED` 0 | As `FONT_FAMILY_SANS`. |
| `FONT_FAMILY_SANS` 1 | Plain letters. |
| `FONT_FAMILY_SERIF` 2 | Letters with small feet, as in a book. |
| `FONT_FAMILY_ROUNDED` 3 | Round letters. |

Proto:

```
message SaveBrandRequest { Brand brand = 1; }

message Brand {
  string church_name = 1;
  string background = 2; // #rrggbb, as are the others
  string surface = 3;
  string text = 4;
  string muted = 5;
  string accent = 6;
  string on_accent = 7;
  FontFamily heading_font = 8;
  FontFamily body_font = 9;
  string logo_asset_id = 10; // empty: none
}
```
