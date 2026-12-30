# Read and save a notebook

What to do when files are missing or half delivered, and how to save without losing anyone’s ink.

## Reading a notebook

1. Read `manifest.json`. If there is none, the folder is not a notebook.
2. For each entry in `pages` that is not also in `removedPages`, read the page’s `page.json` and
   `ink.json` from its folder, and its `objects.json` and `notes.json` if there are any.
3. Sort the pages by `order`, then by id.

Two things can be out of step, because a sync service may deliver a notebook one file at a
time, or keep one iPad’s manifest and another’s pages. A reader should cope with both:

- **A page in the manifest whose files are missing.** Read it as a blank page with no dates. It
  keeps its place, and when the real files arrive they win.
- **A page folder the manifest does not list**, and `removedPages` does not either. It holds
  someone’s ink, so take it in as a page at the end of the notebook. If there are several, add
  them in order of id. Give each an `orderModified` of “never”, so that the place another copy
  gave it wins.

A file that is not valid JSON, an id that is not a UUID, a tool, pattern or weight that is not in
the lists above, an object that is neither text nor a picture nor a cover nor a link: these are
errors. Name the file, and do not open the notebook as if it were whole.

## Saving a notebook

- **The same notebook must give the same bytes.** Sorted keys, sorted lists, and the rules for
  numbers and dates above make that so. A file that has not changed can then be left alone, and
  a sync service uploads only what did change. Lumora Teach compares each file with what is
  saved and writes only those that differ.
- **Replace each file in one step**: write a temporary file beside it and rename it over the
  old one. Write a new file in `assets/` before the page that names it, the page files next and
  the manifest last. A save that is cut short then
  leaves a notebook that still reads, by the two rules above.
- **Delete the folder of a page when it is erased**, after adding it to `removedPages`.
- **Leave everything else alone**: `assets/`, and any file you do not know, wherever it is.
