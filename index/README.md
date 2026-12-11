# Index

The term list for the PDF's index. CRC expects the author to supply the
index, so it ships with the manuscript. It is built last, after the hand
edit; until then this folder only collects terms, and nothing here affects
the book.

## How the index will be built

Quarto builds a PDF index with LaTeX's `\index{}` command
(<https://quarto.org/docs/books/book-structure.html#creating-an-index>):

- The preamble loads `makeidx` and calls `\makeindex`, and `\printindex`
  after the body prints the index. Quarto runs `makeindex` itself during the
  PDF build, and ignores `\index{}` in the HTML.
- The CRC preamble (`latex/crc-preamble.tex`) already loads `makeidx`.
  `krantz.cls` sets the index in two columns and lists it in the table of
  contents, so that build needs only `\printindex`. The online PDF would use
  `imakeidx` with `intoc=true, columns=2`, as Quarto's docs show, if it gets
  an index too.

Rather than `\index{}` commands typed into the chapters, a Lua filter will
read `terms.yml` and add them at render time, in the PDF only. Editing a
chapter re-runs its code at the next render, while a filter doesn't, and a
list kept in one place survives the hand edit's rewrites.

The filter will tag, for each entry:

- a section heading that contains a match;
- an italicized match, where the book defines a term (`*lifetime*`);
- otherwise, the first match in each section.

It skips code blocks, tables (the chapter summaries), and appendix C, whose
concept map would add a page to nearly every entry.

For a spot the rules miss, type an `\index{}` command into the chapter;
Quarto drops it from the HTML. Give it the same heading as `terms.yml`, in
`makeindex`'s form, or it becomes a separate entry:

- `\index{ownership}`, and `\index{ownership!moves}` for a subentry.
- `\index{Option@\texttt{Option}}` for code: the text before `@` is the
  sort key.
- A `!`, `@`, `|`, or `"` in the heading itself takes a `"` before it:
  `\index{println"!@\texttt{println"!}}`.

## `terms.yml`

One item per index heading:

```yaml
- entry: ownership
  match: [ownership, owner, owns]
  sub:
    - entry: moves
      match: [move, moves, moved]
      chapters: [sec-ownership, sec-closures]
- entry: "`NA`"
  chapters: [sec-types, sec-missingness, sec-extending-r]
  see-also: ["`Option`", missing values]
```

| Field | Meaning |
|---|---|
| `entry` | The heading as printed. Backticks set it in code font and `**...**` in bold, as in the chapters. Required. |
| `match` | What marks the term in the text. Defaults to `entry`. |
| `chapters` | Chapter ids (`sec-...`) to look in. Defaults to the whole book. Applies only to the item that sets it, not to its subentries. |
| `sub` | Subentries, one level down, with the same fields. |
| `see` | Other entries to send the reader to, with no page numbers for this one. |
| `see-also` | Other entries to point to, after this one's pages. |

How a `match` item is found:

- A plain word or phrase matches whole words, ignoring case: `move` finds
  "Move" and "move" but not "remove". List each form the book uses
  (`move, moves, moved`).
- An item in backticks matches inline code: the same code, or code that
  starts with it, so `` `Option` `` finds `Option<f64>`. An item ending in
  `()` also matches calls and method calls: `` `entry()` `` finds
  `counts.entry(outcome)`.
- An item in `**...**` matches the same bold text.

Common words need `chapters`, or they index every passing use: "move"
belongs to the chapters that teach moves, not to "move a slow piece into
Rust". The targets of `see` and `see-also` must be top-level entries.

## Writing entries

- Write headings plainly, as a reader would look them up. The filter
  handles `makeindex`'s special characters (`!`, `@`, `|`, `"`), so
  `` `println!` `` needs no escaping here, and it sorts code entries by
  their text without the backticks.
- R terms point to their Rust counterparts with `see-also`. R readers look
  up `NA` or `lapply()`, not `Option` or iterators. Appendix C's concept
  map lists the pairs.
- Qualify a heading with "(R)" only where the two languages share the word,
  as in "packages (R)" next to "crates".
- Add a term when you notice one during the hand edit, and prune the
  entries that index passing mentions once the PDF index exists.
