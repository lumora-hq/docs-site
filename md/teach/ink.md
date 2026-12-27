# Ink

Every stroke on a page is in its ink.json, with where the pen was, when, and how hard it pressed.

## The file

| Key | Value | If missing |
|---|---|---|
| `formatVersion` | `1` | `1` |
| `modified` | When ink was last added or erased | never |
| `pointLayout` | The names of the numbers kept for each sample of a stroke, in order | the ten names below |
| `removedStrokes` | The ids of every stroke ever erased from the page | none |
| `strokes` | The strokes on the page | none |

**An erased stroke’s id stays in `removedStrokes` for good**, for the same reason an erased page
stays in `removedPages`. A stroke whose id is in `removedStrokes` is not on the page, even if it
is also in `strokes`.

**The order of `strokes`** is the order they are drawn in, oldest first: by `createdAt`, and for
two strokes begun in the same millisecond, by id, lower first. Lumora Teach writes them sorted
and one to a line.

A stroke:

| Key | Value | If missing |
|---|---|---|
| `id` | The stroke’s id. Required. | |
| `tool` | The ink: `"pen"`, `"monoline"`, `"fountainPen"`, `"marker"`, `"pencil"`, `"crayon"`, `"watercolor"` or `"reed"`. Required. | |
| `color` | The ink’s colour. Required. | |
| `createdAt` | When the stroke began | never |
| `points` | The samples along the stroke, as one flat list of numbers | no samples |
| `transform` | Six numbers, `[a, b, c, d, tx, ty]`: a transform applied to the whole stroke | `[1,0,0,1,0,0]`, which changes nothing |
| `randomSeed` | A whole number from 0 to 4294967295. Inks with a random texture use it, so the stroke looks the same wherever it is drawn. | `0` |
| `mask` | The part of the stroke still showing after a partial erase. Left out when the stroke is whole. | the stroke is whole |

## Points

A stroke is a run of samples, and each sample is several numbers. They are written end to end
in one list, not as an object for each sample: a page can hold tens of thousands of samples, and
naming ten keys for every one would make the file many times larger.

`pointLayout` says which numbers a sample has and in what order. Version 1 always writes these
ten, so the first ten numbers in `points` are the first sample, the next ten the second, and so
on:

| Position | Name | What it is | If the name is not in `pointLayout` |
|---|---|---|---|
| 0 | `x` | Across the page, in points | must be there |
| 1 | `y` | Down the page, in points | must be there |
| 2 | `timeOffset` | Seconds since the stroke began | `0` |
| 3 | `width` | Width of the tip, in points | `1` |
| 4 | `height` | Height of the tip, in points | the same as `width` |
| 5 | `opacity` | From 0 to 1 | `1` |
| 6 | `force` | How hard the pencil pressed | `1` |
| 7 | `azimuth` | The pencil’s direction round the page, in radians | `0` |
| 8 | `altitude` | The pencil’s angle above the page, in radians | `1.571`, upright |
| 9 | `secondaryScale` | A second scale some inks use for texture | `1` |

To read `points`, take the length of `pointLayout` as the size of a sample, and find each number
by the place of its name in `pointLayout`. Step over a name you do not know. The count of
numbers in `points` must be a whole number of samples. A sample’s position is where the pencil
was before the stroke’s `transform` is applied.

## Mask

A mask is an outline, written as a list of steps. Each step is a list: a letter, then numbers.
The letters are those of an SVG path.

| Step | Meaning |
|---|---|
| `["M", x, y]` | Move to a point |
| `["L", x, y]` | A straight line to a point |
| `["Q", cx, cy, x, y]` | A curve to `x, y` with one control point |
| `["C", c1x, c1y, c2x, c2y, x, y]` | A curve to `x, y` with two control points |
| `["Z"]` | Close the outline |
