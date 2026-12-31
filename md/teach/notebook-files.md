# The notebook file

A notebook is a folder of ordinary files. With this description and a JSON parser you can read one, or write one, without Lumora Teach.

The church owns its notebooks, so nothing in one needs this app to be understood. And a notebook changed on two devices has to come back together with no ink lost, so [everything in it merges by a written rule](/teach/merging).

This is format version 6. Version 2 added typed text and pictures on a page, version 3 covers, version 4 links between pages and the speaker’s own notes, version 5 recordings, and version 6 [personal notebooks](#personal). A notebook is written as the lowest version that has what is in it: one of ink alone is still version 1.

## The folder

A notebook’s folder has a name ending in `.lumoranotebook`. On an iPad or a Mac it shows as one
file; its uniform type identifier is `xyz.lumorahq.teach.notebook`. Anywhere else it is a plain
folder.

```
Romans 8.lumoranotebook/
  manifest.json                 the title, and the pages in order
  pages/
    <page id>/
      page.json                 the page's size and paper
      ink.json                  the page's strokes, and the ids of erased strokes
      objects.json              the page's text, pictures, covers and links, if it has ever had any
      notes.json                the speaker's own notes about the page, if it has ever had any
  assets/                       the images and PDFs the pages show, and any audio
```

Each page has a folder of its own so that work on two different pages never touches the same
file. Drawing on a page changes that page’s `ink.json` and nothing else.

`assets/` holds the images and PDFs that pictures on the pages name; see [assets/](/teach/text-and-pictures#assets). Any
program that saves a notebook must leave the files in `assets/`, and any other file it does not
know, exactly as it found them.

## Rules for every file

**Text.** Files are JSON in UTF-8. Lumora Teach writes them with the keys of each object in
alphabetical order, two spaces of indent, and a line break at the end. A reader must not depend
on any of that.

**Ids.** A notebook, a page and a stroke each have an id, a UUID written in lower case:
`1b4e28ba-2fa1-4d3b-a3f5-ef19b5a7c801`. An id never changes and is never used again. A page’s
folder is named with its id. A reader accepts upper case.

**Dates.** A date is text in UTC to the millisecond: `2026-12-25T10:30:00.000Z`. A reader should
also accept a date with no fraction, with a longer one, or with an offset such as `+02:00` in
place of `Z`. A date that is missing means 1970-01-01, which is to say “never set”.

**Numbers.** A number is written in plain decimal, never with an exponent, and with no zeros
left on the end: `12`, `12.5`, `-0.125`. Numbers are rounded, halves away from zero:

- to 3 decimal places in a stroke’s `points` and `mask`;
- to 6 decimal places everywhere else.

A value that is not a number, or is infinite, is written as `0`. A value beyond a thousand
million either way is written as a thousand million. Lengths and positions are in points, 72 to
the inch, measured from the page’s top-left corner with y growing downward.

**Colours.** A colour is four numbers from 0 to 1 in sRGB: `[red, green, blue, alpha]`. A reader
accepts three, and takes alpha as 1.

## Versions

Every file has `formatVersion`: the lowest version of this
format that has everything in the file. `page.json` and `ink.json` have not changed since version
1 and say `1`. `objects.json` came with version 2 and says `2`, or `3` if there is a cover in it, or
`4` if there is a link. `notes.json` came with version 4 and says `4`.
The manifest says the highest that any page’s `objects.json` does, and `1` if no page has one. Notes
do not raise it: a program that does not know `notes.json` leaves the file as it is and shows the
page as it should be, so it has no need to refuse the notebook. The files of a recording came with
version 5 and say `5`, and do not raise the manifest either, for the same reason. The manifest of a
[personal notebook](#personal) says `6`, whatever is on its pages, and is the only file that does. So
an app that knows only version 1 opens a notebook of ink alone, and refuses one it would show with
things missing; and one that knows only version 2 refuses a notebook with covers, which it would
otherwise show with what they hide in plain view. One that does not know version 6 refuses a personal
notebook, which it would otherwise show to the room. Once the last cover is removed it can open the
notebook again. A reader must refuse a file whose `formatVersion`
is greater than the newest it knows, and say so plainly: the notebook was saved by a newer
version of the app. It must not guess. Check the version before reading anything else in the
file, as a newer version may have changed the file’s shape.

## Keys you do not know

 A reader ignores them. This lets a later release add a key without a
new version. See [Changing the format](/teach/notebook-files#changing-the-format) for when that is allowed.

## manifest.json

| Key | Value |
|---|---|
| `format` | `"xyz.lumorahq.teach.notebook"`. It says what the file is. Earlier versions of Teach wrote `"org.lumora.teach.notebook"`, so a reader should take either. |
| `formatVersion` | `6` if the notebook is [personal](#personal), otherwise `4` if there is a link on any page, otherwise `3` if there is a cover, otherwise `2` if any page has an `objects.json`, otherwise `1`. Required. |
| `id` | The notebook’s id. Required. |
| `title` | The notebook’s title. Empty if missing. |
| `titleModified` | When the title was last changed. |
| `kind` | What the notebook is for: `"teaching"` or `"personal"`. See [Personal notebooks](#personal). `"teaching"` if missing. |
| `kindModified` | When the kind was last changed. |
| `created` | When the notebook was made. |
| `pages` | The pages: a list of objects, described below. |
| `removedPages` | The pages that were erased: a list of objects, described below. |

<a id="personal"></a>**Personal notebooks.** One whose `kind` is `"personal"` is the writer’s own, for study and prayer.
A program must never show it on any screen but the writer’s: not on a projector, not in Lumora Present, and not to people
who edit a notebook together. A `kind` that a program does not know is to be treated as `"personal"`, as the safe
mistake to make.

An entry in `pages`:

| Key | Value |
|---|---|
| `id` | The page’s id. Required. |
| `order` | The page’s order key. Pages are shown sorted by this. See [Page order](/teach/merging#page-order). |
| `orderModified` | When the page was last put where it is. |

An entry in `removedPages`:

| Key | Value |
|---|---|
| `id` | The erased page’s id. Required. |
| `removed` | When it was erased. |

**The order of pages** is by `order`, compared byte by byte as plain text, and not by where an
entry sits in the list. Two pages with the same `order` go by id, lower first. Lumora Teach
writes the list already sorted.

**An erased page stays in `removedPages` for good.** That record is what keeps the page erased
when another iPad, which still has it, sends its copy. A page listed in `removedPages` is not a
page of the notebook, whatever else the package holds.

The manifest has no “last modified” date. That would have to be rewritten on every stroke, and
then two iPads drawing on different pages would both change the manifest. When a notebook was
last changed is the latest date anywhere in its files.

## page.json

| Key | Value | If missing |
|---|---|---|
| `formatVersion` | `1` | `1` |
| `size` | `{"width": …, "height": …}`, in points | 1280 by 720 |
| `sizeModified` | When the size was last changed | never |
| `paper` | The paper, described below | blank white paper |
| `paperModified` | When the paper was last changed | never |

`paper`:

| Key | Value | If missing |
|---|---|---|
| `pattern` | `"blank"`, `"ruled"`, `"grid"` or `"dotted"` | `"blank"` |
| `background` | The paper’s colour | white, `[1,1,1,1]` |
| `line` | The colour of the rules, grid or dots | `[0.78,0.8,0.84,1]` |
| `spacing` | The distance between rules, grid lines or dots, in points | `32` |

## Changing the format

A release may add a key without a new version only if an app that does not
know the key does no harm by ignoring it. Bear in mind that an older app drops keys it does not
know when it saves the file again.

Anything else needs a new `formatVersion`: a new tool or paper pattern, a new kind of object or
of file a page cannot be shown without, a change to what an existing key means. That is why text
and pictures made version 2, covers version 3, links version 4, and personal notebooks version 6. Notes and recordings have version numbers of their own files only, because an app that leaves those files alone does no harm. An app that sees a
version newer than it knows refuses the notebook and asks to be updated, which is what keeps an
old app from damaging a new notebook.
