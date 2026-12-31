# Merge two copies

When two iPads changed the same notebook, these rules join the copies. Every device arrives at the same result.

## What it is for

When a notebook is changed on two iPads before either has seen the other’s changes, the sync
service ends up with two copies. Lumora Teach reads both and joins them by the rules below.
Nothing is asked of the person.

The rules are chosen so that the answer does not depend on which copy is “mine” and which is
“theirs”, on the order several copies are joined in, or on how many times the same copy is
joined. Every iPad that sees the same copies arrives at the same notebook, byte for byte.

Two copies are of the same notebook only if the manifests have the same `id`. Copies with
different ids are different notebooks and are never merged.

Before comparing, put both copies in the form this page describes: numbers rounded, dates to
the millisecond.

**Sets that only grow: take everything from both.**

- `removedPages`: every id in either copy. If both have an id, keep the earlier `removed` date.
- `pages`: every page in either copy, except those in the merged `removedPages`. A page in both
  copies is merged as below.
- `removedStrokes`, for a page: every id in either copy.
- `strokes`, for a page: every stroke in either copy, matched by id, except those in the merged
  `removedStrokes`.
- `removedObjects`, for a page: every id in either copy.
- `objects`, for a page: every object in either copy, matched by id, except those in the merged
  `removedObjects`. An object in both copies is merged as below.
- `assets/`: every file in either copy.

So **erasing wins**. A stroke erased on one iPad is gone, even if the other iPad still has it
and went on drawing around it. The same is true of an object, even one the other iPad has since
changed, and of a page. To bring back something erased, as
undo does, add it again under a new id.

**Single values: the one changed last wins.** Each of these has its own date, and the copy with
the later date gives the value and the date:

| Value | Its date |
|---|---|
| `title` | `titleModified` |
| `kind` | `kindModified` |
| a page’s `order` | `orderModified` |
| a page’s `size` | `sizeModified` |
| a page’s `paper`, as a whole | `paperModified` |
| an object’s `order` | `orderModified` |
| an object’s `frame` | `frameModified` |
| an object’s `text`, `picture`, `cover` or `link`, as a whole | `contentModified` |
| a page’s notes, the `text` in `notes.json` | `textModified` |

An object’s frame and content have a date each, so that text moved on one iPad and reworded on
the other comes back moved and reworded.

If the dates are equal and the values differ, the value that sorts later as text wins, compared
byte by byte. The one exception is `kind`, where `"personal"` wins. For `title`, `order` and the notes the text is the value itself. For `size`, `paper` and
`frame` it is the value as this format writes it on one line with no spaces, such as
`{"height":720,"width":1280}`, and for an object’s content it is that of an object with the one
key, such as `{"picture":{"asset":"map.png","fit":"fit"}}`. Which value wins a tie is of no importance. That every iPad picks
the same one is.

**The rest.**

- `created`: the earlier.
- `modified`, in `ink.json` and in `objects.json`: the later.
- Two strokes with the same id but different content. An id is meant to name one stroke for
  good, and a stroke that is moved or recoloured is erased and added again under a new id, so
  this should not happen. If it does, keep the stroke that sorts later as text, written on one
  line as in the example.

**A date for an edit is never earlier than the date it replaces.** When Lumora Teach changes a
value, the new date is the time now, or one millisecond after the old date if the iPad’s clock
is behind it. Without that, an iPad with a slow clock would lose its own edits. A program that
edits a notebook must do the same.

## Page order

Pages are sorted by `order`, a short piece of text, and not by number. To put a page between
two others, give it a key that sorts between theirs. No other page changes, which is what lets
two iPads add and move pages at the same time: each change touches one page’s key, and the
merge takes each page’s latest key.

Any text will sort, so a reader needs to know nothing more. To make keys that Lumora Teach can
go on putting pages between, a writer should follow its scheme:

- A key is made of the 62 characters `0-9`, `A-Z`, `a-z`. That is also their order as text.
- Read a key as a fraction in base 62: `V`, the 32nd of the 62, is a half. `V0W` is a little
  more than `V`.
- A key never ends in `0`.
- The first page of a notebook gets `V`.
- A page at the end gets a key a little after the last; a page at the start, a little before
  the first; a page between two others, one about half way between. Any key strictly between
  the neighbours will do.

Two iPads that each add a page at the same place will give both pages the same key. That is
allowed: the two sort by id, the same way round everywhere. When a page later has to go between
two pages with the same key, there is no key between them, and Lumora Teach gives every page in
the notebook a fresh key.
