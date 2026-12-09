# Tables

Table mode shows a table's text as a grid, without changing the file. Four
kinds of table are read the same way, with the same keys:

- **A delimited file**: `.csv`, `.tsv`, or any file whose every line splits into
  the same number of fields.
- **A Markdown pipe table**: rows written between `|` marks, with a `| --- |` row
  under the heading.
- **A delimited stretch inside a document**: a few comma-, tab- or `|`-separated lines
  pasted into a chapter, or the entries of a code table.
- **A new table you make** with `:table`.

## When table mode turns on

**Opening a `.csv` or `.tsv` file** opens it as a table, filling the window.
The table belongs to the window it is drawn in: move the
keys to another window and this one still shows the grid, with its own scroll
and the cell you left it on; come back and you are in the same cell, at the
same level. Two windows on one file each keep their own place.

**Opening any other file whose lines all split the same way** opens it in the
basic table view. yumete tries tab, comma, semicolon and `|`, and takes the
first one that appears the same number of times on every line and gives at
least two columns. A Markdown table is never read as `|`-separated text. The
status line says what it guessed:

```
this file looks Tab-delimited, so it opens as a table; ␣t o for the source
```

If the guess is wrong, `Space t o` once is remembered for that file, which then
opens as plain text; `Space t b` there undoes the choice. The 200 most recent
files are remembered.

**Starting with `--table`** reads the file as a table even when nothing would
guess it:

```sh
ye --table prices.txt
```

**`:table-delimiter <c>`** reads the file as a table cut by that character
(`tab`, `space`, `comma`, `semicolon`, or the character itself) and remembers it
for that file. In a Markdown or Typst document it reads only the stretch under
the cursor and remembers nothing, so the chapter stays prose.
`:table-delimiter auto` forgets the choice.

**A Markdown pipe table** turns on by itself when the cursor reaches one of its
rows. In Markdown, only a table that parses counts: it needs its `| --- |` row,
and it must not sit inside a code fence.

**A delimited stretch inside a document** turns on when you ask. Put the cursor on
one of its lines and run `:table-render basic`. See
[A table inside a document](#a-table-inside-a-document).

**`:table 3 4`** writes a new, empty pipe table on the line the cursor is on: three
rows (the heading counts as one) by four columns. The line must be blank. Up to
200 rows and 32 columns. You start typing in the first heading cell, and `Tab`
moves to the next.

```
| Name | Age |     |     |
| ---- | --- | --- | --- |
|      |     |     |     |
|      |     |     |     |
```

## The three views

The same table can be drawn three ways. Choose one with a key from the `Space t`
group or with `:table-render`:

| View | Key | Command | What you see |
| --- | --- | --- | --- |
| Source | `Space t o` | `:table-render off` | The file as you typed it. |
| Basic | `Space t b` | `:table-render basic` | The text, with the columns lined up. |
| Window | `Space t t` | `:table-render window` | Only the table, drawn as a grid, filling the window. |

`:table-render` with no word says which view you are in. `Space t q` leaves the
window view for the view you came from.

Here is one small file in each view.

```
title,author,year
Rain Notes,Lin,1998
Glass River,Okafor,2011
```

Source:

```
1  title,author,year
2  Rain Notes,Lin,1998
3  Glass River,Okafor,2011
```

Basic:

```
             1      2    3
1  title      ,author,year
2  Rain Notes ,Lin   ,1998
3  Glass River,Okafor,2011
```

Window:

```
             1      2    3
   title       author year
1 ┆Rain Notes ┆Lin   ┆1998┆
2 ┆Glass River┆Okafor┆2011┆
```

### Source

The file exactly as written: lines wrap as usual, and every key means what it
means in any other text.

### Basic

Every character stays visible; the view only adds to the screen.

- **The columns line up**, with spaces drawn after short cells that the file
  does not gain. Widths are measured in terminal columns, so a column of Chinese
  mixed with Latin text lines up too:

  ```
  | 字 | reading | strokes |
  | -- | ------- | ------- |
  | 木 | mu      | 4       |
  | 森 | sen     | 12      |
  ```

- **A row of column numbers** sits above the heading. These are the numbers that
  the `Space t` keys count with (see [Sorting](#sorting) and
  [Searching and jumping](#searching-and-jumping)). `:table-numbers off` hides it.
- **Table rows do not wrap.** One row is one line on screen, however long.
- **`Tab` and `S-Tab` move by cell.** Every other key keeps its ordinary meaning:
  `h` `j` `k` `l` move by character, and `j` on the last row walks out into the
  paragraph below.
- **The status line** shows the row, the column number and the column name:
  `Row 7, Col 2 [author]`.

In a Markdown file, the basic view is on by default: every pipe table on the page
is drawn lined up, whether or not the cursor is in it.

### Window

The window view gives the whole window to one table.

- **The delimiters are drawn as rules** between the columns.
- **The heading is frozen** on the top line and stays there as you scroll. It is
  drawn, not stood on: the cursor starts on the first data row, and `k` on that
  row goes no further.
- **Row numbers are the table's own.** The first data row is row 1, whatever line
  of the file it is on. Every number you type in this view counts the same way.
- **Keys work on cells.** `h` `j` `k` `l` move from cell to cell, and the cell is
  the unit you copy, delete and replace. To edit characters inside a cell, press
  `Enter`. See [Moving and editing in the window](#moving-and-editing-in-the-window).
- **You stay in the table.** `gg`, `ge`, `:120` and search all stop at the first or
  last row of this table, and the status line says so. To leave, press
  `Space t q` (back to the view you came from), `Space t o` (source), or
  `Space t b` (basic).
- **`Space t ]` and `Space t [`** move to the next or previous pipe table in the
  file. The column names, numbers and widths come from that table.

A `.csv` opens straight into the window view. A Markdown table goes into it only
when you press `Space t t`.

#### Column rules

`:table-rules` sets how the window view separates the columns:

| Command | Drawn |
| --- | --- |
| `:table-rules line dash` | a dashed line `┆` (the default) |
| `:table-rules line` | a solid line `│` |
| `:table-rules line double` | a double line `║` |
| `:table-rules color` | a light background on each column, with a gap between |
| `:table-rules off` | nothing; the alignment alone separates them |
| `:table-rules` | says which one is in use |

To make the choice permanent, set it in the config file:

```toml
[editor]
table_rules = "off"
```

#### Wide cells

A column grows to fit its widest cell, up to 32 terminal columns. When the whole
table fits the window with room to spare, the columns that hit that limit share
the rest of the window's width, never more than their widest cell. `Space t w`,
in the window view only, cycles between three ways to draw a longer cell:

- **Wrapped** (the default): the rest of the cell continues on the lines below,
  inside its own column. A row is as tall as its tallest cell, and the row number
  appears on its first line only. `[editor] table_row_lines = N` caps a row at
  N lines, the last ending in `…`; the row under the cursor still opens whole,
  and the default `0` sets no cap. In a wide window a wrapped column takes the
  spare width too, so it wraps onto fewer lines.

  ```
  1 ┆1  ┆short                           ┆
  2 ┆2  ┆This cell holds a rather long   ┆
    ┆   ┆sentence that goes on well past ┆
    ┆   ┆thirty-two columns of width     ┆
  ```

- **Folded**: the cell is cut at the column width, and a `>` marks the cut.

  ```
  1 ┆1  ┆short                           ┆
  2 ┆2  ┆This cell holds a rather long s>┆
  ```

- **Whole**: every column is as wide as its widest cell, up to the width of the
  window. The table scrolls sideways.

Moving onto a folded cell does not unfold it. To read one, open the record
panel in the sidebar (`Space t I`), which wraps the whole value, or press `i`,
which unfolds that one cell until `Esc`. While you type in a folded
cell, it scrolls sideways under the cursor, and a `<` at its start shows that part
of it is out of view.

The source and basic views always draw every cell whole.

## Moving and editing in the window

In the window view the keys work on whole cells at the **cell level**, and on
characters **inside a cell**.

| Key | What it does |
| --- | --- |
| `Enter` | go inside the current cell |
| `Esc` | come back out to the cell level |

The status line shows where you are: `TBL.NOR` at the cell level (`TBL.SEL`
while selecting whole cells), `CEL.NOR` inside a cell (`CEL.SEL` while selecting
characters), `CEL.INS` while typing.

`Esc` at the cell level clears a count or a selection, as everywhere else. It
never leaves the table.

### At the cell level

The current cell is marked by a faint ground and its two side rules turning
gold; `[editor] table_cell = "fill"` gives it a gold ground instead. There is no
text cursor.

| Key | What it does |
| --- | --- |
| `h` `l` | previous / next cell in the row |
| `j` `k` | same column, next / previous row |
| `Home` `End` | first / last cell of the row (also `0` `$` under the vim keymap) |
| `Tab` `S-Tab` | next / previous cell, wrapping to the next or previous row |
| `C-d` `C-u` | half a page down / up, staying in the same column |
| `C-f` `C-b` | a full page down / up, staying in the same column |
| `i` | start typing at the start of the cell |
| `a` | start typing at the end of the cell |
| `c` | clear the cell into the register and start typing a new value |
| `A-c` | the same, but leave the register alone |
| `d` | clear the cell into the register; the delimiter stays |
| `A-d` | clear the cell, but leave the register alone |
| `y` | copy the cell |
| `Y` | copy the whole row, as text |
| `x` | select the whole row; press again to add the next row |
| `%` | select the whole table, heading included |
| `v` then `h` `l` | extend the selection along the row, a whole cell at a time |
| `p` `P` | put a copied row below / above this one |
| `R` | write what you copied over the cells here |
| `o` `O` | open a new row below / above and start typing in its first cell |
| `t` | the table menu, the same as `Space t` |

Letters at the cell level are commands, not text: `x` does not replace the cell
with "x", as in a spreadsheet. `c`, the new value, `Esc` does, and one `u`
undoes it.

A mouse click selects a cell. A double click goes inside it, with the cursor on
the character you clicked.

Under the vim keymap, `d`, `c` and `y` wait for a second key, as in vim: `cc`,
`dd` and `yy` act on the cell.

### Inside a cell

Inside, `h` `l`, `w` `b` `e`, the operators and selections mean what they mean
outside a table, with the cell's edges as the walls:

- `gg` and `ge` go to the first and last character of the cell. `Home` `End`
  and `gh` `gl` do the same, and so do `0` `$` under the vim keymap.
- `w`, `b` and `e` never leave the cell, and neither do operators built on them,
  so `dw` cannot eat a delimiter.
- `h` at the first character and `l` at the last step into the next cell. `l` at
  the end of a row goes to the first cell of the next row; `h` at the start goes
  to the last character of the cell before.
- `j` and `k` step through the lines of a cell that has several (a wrapped cell,
  or one with a line break in it), and leave the cell at its last line. On a
  wrapped cell they land at the start of each line as it is drawn, between words.
- `o` and `O` open a new line inside the cell, not a new row.
- `t` is till again, as outside a table. To reach the table menu from inside, use
  `Space t`.

### Typing

While you type, the arrow keys move as `h` `j` `k` `l` do inside a cell, and:

- **`Tab`** goes to the next cell and **`S-Tab`** to the previous one; `Tab` in
  the last cell of the table opens a new row.
- **`Backspace`** at the start of a cell stops, and says so.
- **`Enter`** in a CSV or TSV cell puts a line break into the cell, quoted for
  you and drawn as `␊`. In a pipe table `Enter` does nothing.
- **`Esc`** returns to the level you came from: to the cell level if you pressed
  `i` there, inside the cell if you pressed `i` inside.

### Copying and putting back

Only a whole row is *inserted*; everything else is written *over* cells that are
already there.

- **`p` and `P` put rows.** Select a row with `x`, copy it with `y`, move, and
  press `p` to put it below or `P` above. If the register holds a cell rather than
  a row, `p` says so and suggests `R`.
- **`R` writes over.** A single cell goes over the current cell. A run of cells
  (copied with `v`, `l`, `y`) goes over the same number of cells from here to the
  right, delimiters kept. If the row does not have that many cells left, nothing
  changes and yumete says how many fit. A copied row goes over the current row.
- **A block from a spreadsheet** (tab-separated text, as Excel, Numbers,
  LibreOffice and browser tables copy it), pasted with the terminal's paste or
  put with `R`, fills right and down from the current cell. A pipe table grows
  extra rows and columns as needed. A CSV's columns are fixed, so a block that
  does not fit is refused.

## Editing in the basic view

In the basic view most keys are the page's own, and:

- `Tab` and `S-Tab` move by cell, in Normal mode and while typing.
- `mi l` selects the current cell, so `mi l c` replaces it. See
  [Match mode](../reference/match.md#cells-and-changes).
- The `Space t` group works the same as in the window view.
- A Markdown table stays lined up while you type.

## Rows and columns

The `Space t` menu lists only the keys that work in the table you are in.

| Key | What it does |
| --- | --- |
| `Space t r` | add a row below |
| `Space t R` | add a row above |
| `Space t d` | delete this row |
| `Space t j` | move this row down |
| `Space t k` | move this row up |
| `Space t c` | add a column to the right |
| `Space t C` | add a column to the left |
| `Space t D` | delete this column |
| `Space t h` | move this column left |
| `Space t l` | move this column right |
| `Space t y` | copy this whole column |
| `Space t p` `Space t P` | put a copied column in to the right / left of this one |
| `Space t v` | write a copied column over this one |
| `Space t <` `Space t =` `Space t >` | align this column left, centre or right |
| `Space t F` | line the table up in the file |
| `Space t H` | switch whether the first row is a heading |

Not every table has every key:

| Table | Missing keys |
| --- | --- |
| Markdown pipe table | `Space t H`, `Space t e` |
| CSV, TSV and other table files | `Space t c` `C` `D` `h` `l`, alignment, `Space t F` |
| [A stretch inside a document](#a-table-inside-a-document) | all that change rows or columns |

The heading row cannot be deleted. If you delete every data row, the table stays,
with only its heading; `o`, `O`, `p` and `Space t r` add a row again.

### Headings

`Space t H` (or `:table-header off`) makes the first row an ordinary data row,
as in a code table, and the columns are named by number; again (or
`:table-header on`) changes back. To edit the column names of a CSV without a
`datapackage.json`, turn the heading off, edit row 1, and turn it back on.

### Lining up a Markdown table in the file

The basic view draws a Markdown table lined up on screen, but the file keeps the
spaces you typed. A table written without its outer pipes (`a | b` over
`--- | ---`, which GitHub allows) is read as one too. `Space t F` writes the
alignment into the file, measured in terminal columns, adds the outer pipes, and
a `| --- |` row if there is none. yumete does not do this on its own: editing one
cell changes only that cell, so a loose table stays loose, and one already
lined up in the file stays lined up.

`Space t <`, `Space t =` and `Space t >` change the column's alignment by
rewriting its part of the `| --- |` row (`:---`, `:---:`, `---:`). That row is
drawn, not edited: `c`, `i` and `a` are blocked on it.

## Sorting

A sort always names its column, and runs only when you press `s` or `S`:

| Keys | Sorts by |
| --- | --- |
| `Space t 1s` | column 1, ascending |
| `Space t 1S` | column 1, descending |
| `Space t 0s` | the column the cursor is in (`0` means "this column") |
| `Space t 1,5,9s` | columns 1, 5 and 9, ascending |
| `Space t 1a2d4s` | column 1 ascending, then 2 descending, then 4 ascending |

In the last form, `a` and `d` only note a column and its direction; the final `s`
(ascending) or `S` (descending) names the last column and starts the sort. The
status line shows what you have typed so far, and `Esc` drops it. A bare
`Space t s` does nothing.

Numbers sort as numbers (`9`, `40`, `200`), and everything else by Unicode code
point. The heading row stays on top. `u` undoes a sort.

The same thing as a command:

```
:table-sort 1 a 2 d
```

Here are the books sorted with `Space t 3s` (by year):

```
   title       author year pages
1 ┆Paper Moon ┆Sato  ┆1975┆96   ┆
2 ┆Rain Notes ┆Lin   ┆1998┆212  ┆
3 ┆Salt Road  ┆Ruiz  ┆2003┆458  ┆
4 ┆Glass River┆Okafor┆2011┆340  ┆
```

## Searching and jumping

Besides `/` and `?`, a table can be searched **down its columns**:

| Keys | What it does |
| --- | --- |
| `Space t /` | search down the columns for what the cursor is on |
| `Space t 2/` | search column 2 only |
| `Space t 2-10/` | search columns 2 to 10 |
| `n` `N` | next / previous hit |

At the cell level the search looks for the whole cell; inside a cell, for the
one character under the cursor. The first hit is always the first one in the
first column searched, wherever you started. Each hit is selected, the end
wraps to the start, and two hits in one cell count as two.

If the table names a key column (see [Describing a table file](#describing-a-table-file)),
the search covers every column but that one; otherwise every column, and says
so.

`n` and `N` walk the last search, whichever kind it was. A new `/` takes them back.

`:table-find` gives both directions as a command:

```
:table-find row Lin        line by line, like /
:table-find column Lin     down the columns, shown in the other window
:table-find Lin            no direction: line by line
```

The pattern is a regular expression.

### Going to a cell

| Keys | Goes to |
| --- | --- |
| `Space t 20g` | row 20, same column |
| `Space t 20,3g` | row 20, column 3 |

In the window view, row numbers are the table's own. In the other views they are
the file's line numbers. Either way the cursor stays inside the table.

### Going to a row by name

If the table names a key column, `:table-jump` goes to the row with that name:

```
:table-jump Okafor
```

`C-o` comes back.

## A table inside a document

For a few lines of a file that are a table (prices pasted into a chapter, a code
table's entries, a LaTeX `tabular`), put the cursor on one and run
`:table-render basic` (or `Space t b`).

```
Prices from the market:

apple,3,red
pear,5,green
plum,2,purple

More text.
```

yumete finds the table like this:

- **The delimiter is the mark under the cursor**, any punctuation such as `^`,
  `|` or `、`, as long as the rows agree about it. If you selected some lines
  first, it is the character that appears the same number of times on each.
  Otherwise it tries tab, comma, semicolon, `&` and `|` in that order (a line of
  a Markdown table never counts as a row).
- **The table runs up and down from the cursor** until a line without that
  delimiter. A blank line ends it, and so does a heading.
- **The rows must agree.** Two or three lines must all have the same number of
  fields. From four lines up, two thirds agreeing is enough, and the table is as
  wide as its widest line. If they do not agree, yumete does not draw a table.
- **The first row is data.** The columns are named 1, 2, 3.

You can move by cell, search its columns, sort it,
go to a cell, and copy a column or write one over another (`Space t v` stops at
the table's last line). The keys that add, delete or move rows and columns are
not offered; `:convert-table pipe` makes it a real table first.

When the cursor walks out of the stretch, the table view ends.

## Checking a table

`:table-check` looks over the whole table and lists what is wrong:

- **rows with the wrong number of fields**;
- **a quoted field that does not close on the same line**;
- **a row name used twice**, when the table names a key column. Structure
  marks such as `⿰` do not count.

The list opens in a new buffer, sorted by line. `gf` on an entry goes to that row.
If nothing is wrong, yumete says so in one line and opens nothing.

```
name,code,note
ant,a1,small
bee,b2
ant,a3,again
```

```
3: 2 columns here, 3 expected
```

In a file with several tables, `:table-check` checks the one the cursor is in. The
`| --- |` row is neither checked nor counted.

## What the editor will not let you break

**A row always splits into the same number of cells**, whatever changes the
text: typing, pasting, `R`, the input method, `:s`, and deleting.

- **A delimiter you type into a CSV cell is quoted for you.** Type `Smith, John`
  into a cell and the file gets `"Smith, John"`; remove the comma and the quotes
  go. You never type or see the quotes. A field can also hold a quote (written
  doubled in the file) or a line break.
- **A `|` cannot be typed into a pipe-table cell.** Write `\|` instead, the one
  escape Markdown tables have: `a\|b` is one cell.
- **Pasting text that holds the delimiter is refused**, all of it, with the row and
  column it would have landed in. Pasting into a pipe table escapes `|` as `\|` instead.
- **`:s` checks every row it touches.** A substitution that only changes what is
  inside cells runs as usual. One that would change the number of cells or rows is
  refused with the line number:

  ```
  row 2 would go from 4 cells to 5 — add the t flag to mean it (`:%s/…/…/gt`)
  ```

  Add the `t` flag when you mean it. This holds in every view, the source view
  included.
- **`Backspace` will not join two cells**, and `d` on an empty cell will not delete
  the delimiter beside it.
- **A table is always horizontal.** `:vertical` is refused while a file is in the
  window view, and `--table` overrides `--vertical`.
- **A pipe table inside a vertical page is turned, and read-only there.** Each row
  becomes a column read from the right, the header first, and each column a band
  down the page. A table never runs past the foot of the page: short bands keep
  their depth, and a long cell wraps inside its band, so that row takes several
  columns side by side. The bands stay put as the cursor moves. To edit the
  table, press `Space t t`.

What yumete does *not* do is refuse a broken table. A row with the wrong number of
fields still opens; it is marked, and its missing cells are drawn empty, so you can
fix it in table mode. `:table-check` lists them all.

## Converting and exporting

### Making a pipe table from delimited text

Select some comma-, semicolon- or tab-separated lines and run
`:convert-table pipe`. With no selection, it takes the stretch around the cursor,
up to the nearest blank line on each side. The first line becomes the heading, the
`| --- |` row is added, the columns are lined up, and you are in the table.

```
fruit,price,colour
apple,3,red
pear,5,green
```

becomes

```
| fruit | price | colour |
| ----- | ----- | ------ |
| apple | 3     | red    |
| pear  | 5     | green  |
```

yumete guesses the delimiter from tab, comma and semicolon: whichever appears the
same number of times on every line. It needs at least two lines to guess. If none
fits, nothing changes and the status line asks you to name it:

```
:convert-table , pipe      the source uses commas
:convert-table tab pipe    the source uses tabs
:convert-table ; pipe      any single character works
:convert-table space pipe  spaces
```

`tab` or `\t`, `space` or `\s`, `comma` and `semicolon` name the characters that
are hard to type on the command line. A space is never guessed, only named.

The guess only checks that every line has the same count. Two lines of ordinary text that
each happen to contain one comma will become a two-column table. `u` undoes it.

### Taking a table apart

The other direction turns the pipe table under the cursor into delimited text:

```
:convert-table csv
:convert-table tsv
:convert-table ;
```

The padding goes, and `\|` becomes `|` again. The same command converts between
two delimited forms: `:convert-table tsv` on a CSV makes it tab-separated.
`:convert-table pipe` on something that is already a pipe table is refused.

If a cell already contains the target delimiter, yumete stops and names the row
and column. It does not add quotes for you; choose another delimiter or change
that cell first.

`Space t x` is the same as a menu: `Space t x p`, `Space t x c` and `Space t x t`
convert to pipe, CSV and TSV. The capital letters (`Space t x P`, `C`, `T`) paste
the clipboard as a table in that format, the same as `:paste-table pipe`,
`:paste-table csv` and `:paste-table tsv`.

### Exporting a copy

`:convert-table` changes your file. To leave the file alone and write the table
somewhere else, use `:export`:

```
:export csv
:export tsv
:export csv prices.csv
```

It writes the table under the cursor. Without a name, the file is named after the
document, with the new extension. It works on a pipe table and on a whole table
file, so reading a `.csv` and writing a `.tsv` is one command. The copy keeps the
source file's line endings and byte-order mark. An existing file is not overwritten
unless you add `!` (`:export! csv`). For HTML and Typst export of the whole
document, see [Export](export.md).

## The record panel

The record panel shows the current row as a list, one field per line:

```
╭─Record──2──────────────╮
│                        │
│  1 title  Glass River  │
│  2 author Okafor       │
│  3 year   2011         │
│  4 pages  340          │
╰────────────────────────╯
```

| Key | Opens it |
| --- | --- |
| `Space t i` | floating beside the cursor |
| `Space t I` | in the sidebar |

`Space i` and `Space I` (and `:table-detail on`/`off`) do the same; the key
again closes it. It shows the row you asked about, and empties when you move to
another row until you ask again.

- **Every column is listed, empty ones too**, with its number.
- **In the sidebar, a long field wraps** instead of being cut. The floating
  panel cuts it short with `…`.
- **In a table with a key column**, the panel lists at the top each character of
  the cell that has a row of its own, with that row's number, so a 拆分 cell such
  as `⿰木目` leads to 木 and 目. A character with no row is marked `—`.

The panel works in every kind of table, including code tables with no heading,
where the fields are named by number.

## Describing a table file

Most table files need no description: the delimiter is guessed, the first line
names the columns, and your choices while reading are remembered.

### What yumete remembers for you

Three ways of looking at a file are kept in yumete's own data directory
(`tables.txt`), by file path, never beside the data:

```
:table-delimiter space    read this file cut by spaces (also tab, comma,
                          semicolon, or the character itself)
:table-header off         the first row is data (Space t H flips it)
:table-hide 7             column 7 takes no space and is stepped over
:table-show 7             and is drawn again
```

A hidden column is still read and written. A fresh clone of a project shows
every column.

### `datapackage.json`

What *is* true of the data — column names and types, and which column names a
row — goes in a [Frictionless Data Package](https://datapackage.org/): one
`datapackage.json` in the same folder as the data, listing each table file as a
`resource`.

```json
{
  "name": "division",
  "resources": [
    {
      "name": "parts",
      "path": "parts.csv",
      "dialect": { "delimiter": "\t", "header": false },
      "schema": {
        "fields": [
          { "name": "char", "title": "字" },
          { "name": "parts" },
          { "name": "notes" }
        ],
        "primaryKey": "char"
      }
    }
  ]
}
```

yumete reads, for the resource whose `path` is this file: `dialect.delimiter`
and `dialect.header`, each field's `name`, `title` (shown in the heading
instead of the name) and `type`, and `primaryKey`. A file the package lists
opens as a table automatically. Everything else in the file is left alone.

`primaryKey` is what makes `:table-jump` work, lets `:table-check` find
repeated names, and lets the record panel and `Enter` lead from a cell to the
rows its characters name.

`:table-schema` says how the current table is read: how many columns, the
delimiter, the header setting, and which file it was read from.
`:table-schema write` writes this file's description into the `datapackage.json`
beside it, adding the package if there is none and replacing only this file's
entry if there is one. Nothing is written unless you ask.

A package with an error is not ignored silently: yumete reports what is wrong
with it. Descriptions are for whole table files. A pipe table or a stretch
inside a document has none.

## Commands

Every `Space t` key is listed under [`tables`](../reference/flavor.md#tables)
on the flavour's page, and every command on the
[Commands](../reference/commands.md) page.
