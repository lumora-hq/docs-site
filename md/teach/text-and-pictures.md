# Text, pictures, covers and links

What lies on a page beside its ink, and the speaker’s private notes about the page.

## objects.json

Typed text, pictures, covers and links. Text and pictures lie over the paper and under the ink, so that a
word can be underlined and a place on a map circled. Covers lie over the ink, and hide what is under
them. A page that has never had any of these has no such file.

| Key | Value | If missing |
|---|---|---|
| `formatVersion` | `4` if any of `objects` is a link, otherwise `3` if any is a cover, otherwise `2` | `2` |
| `modified` | When an object was last added, changed or removed | never |
| `objects` | The objects on the page | none |
| `removedObjects` | The ids of every object ever removed from the page | none |

**A removed object’s id stays in `removedObjects` for good**, as an erased stroke’s does, and an
object listed there is not on the page.

**The order of `objects`** is by `order`, compared byte by byte as plain text, and then by id,
lower first. The first is at the back. A cover is over the ink, and so over all text and pictures,
wherever it comes in the list. Lumora Teach writes the list sorted, one object to a line.
The keys are made as those of pages are: see [Page order](/teach/merging#page-order).

An object:

| Key | Value | If missing |
|---|---|---|
| `id` | The object’s id. Required. | |
| `order` | The object’s order key | sorts first |
| `orderModified` | When the object was last put where it is in the order | never |
| `frame` | Where it is on the page: `[x, y, width, height]`, in points. Required. | |
| `frameModified` | When the frame was last changed | never |
| `text`, `picture`, `cover` or `link` | What it is, described below. One of the four is required. | |
| `contentModified` | When the text, the picture, the cover or the link was last changed | never |

An object may reach past the edges of the page. The part outside is not shown.

`text`:

| Key | Value | If missing |
|---|---|---|
| `string` | The words. A line break is a line break. Required. | |
| `size` | The size of the letters, in points | `32` |
| `color` | Their colour | black |
| `weight` | `"regular"`, `"medium"`, `"semibold"` or `"bold"` | `"regular"` |
| `alignment` | `"leading"`, `"center"` or `"trailing"`. Leading is the side the text’s own language starts from. | `"leading"` |

The typeface is the plain one of the system the notebook is read on. The lines wrap at the
frame’s width, starting at its top. Another system’s typeface may need more room than the frame’s
height; show all of the text even so.

`picture`:

| Key | Value | If missing |
|---|---|---|
| `asset` | The name of a file directly inside `assets/`. Required. | |
| `pdfPage` | For a PDF, which of its pages, counted from 1 | the file is an image |
| `fit` | `"fit"`: the whole picture, in the middle of its frame. `"fill"`: the frame covered, and what falls outside it not shown. | `"fit"` |

The picture keeps its shape whatever the frame’s. A PDF’s page is shown on white, whatever the
page’s paper, turned as the PDF says, and cut to its crop box. A reader must refuse a name that
would lead outside `assets/`.

`cover` is an empty object, `{}`: a cover is where its frame is, and no more. It is a solid
rectangle, in a colour the program chooses that can be told from the page’s paper. Whoever shows
the page to anyone but its author must draw it so that nothing under it can be made out, and must
not hand on what is under it in another form, such as the text of a PDF.

**Whether a cover has been lifted is not in the file.** A cover is put down so that a page can be
taught from, and lifted while it is being taught; opened again, the page is as it was prepared,
with every cover down. So a program that reads a notebook must take every cover to be down.

`link`:

| Key | Value | If missing |
|---|---|---|
| `page` | The id of the page it leads to, in this notebook. Required. | |

A link is a place to touch, and draws nothing: what is seen there is the page’s own ink, text or
pictures. Show its frame to the page’s author if you like, and to no one else. The page it names may
have been erased, or not have arrived yet; that is not an error, and the link then leads nowhere.

## notes.json

What the speaker wrote for themselves about the page. It lies beside the page’s `page.json`. A page
that has never had notes has no such file.

| Key | Value | If missing |
|---|---|---|
| `formatVersion` | `4` | `4` |
| `text` | The notes. A line break is a line break. | none |
| `textModified` | When they were last changed | never |

**Notes are private.** They must not be drawn on the page, shown to the room, or put in anything
made from the page to be handed on, such as a PDF. They do go with the notebook itself, whoever it
is given to. Notes that were emptied leave the file behind, with its date, so that an older copy’s do
not come back.

## Assets

Files the pages show, as they are: PNG and JPEG images, and PDFs. Lumora Teach names a file with
the SHA-256 of its bytes in lower-case hexadecimal and its kind: `.png`, `.jpg` or `.pdf`. The
same picture added twice, or on two iPads, is then one file, and a file is never changed once it
is there. Another program may use names of its own, so long as it never gives a name to
different content.

**A picture whose file is missing** is not an error: a sync service may deliver the page first.
Lumora Teach shows a pale panel in its place until the file comes.

**A file no page uses any longer is left where it is.** Another copy of the notebook, not merged
yet, may still use it.
