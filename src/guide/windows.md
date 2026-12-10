# Windows and the sidebar

The screen is divided into **regions** of two kinds:

- **windows**, where you write — one to start with, as many as you split;
- the two **sidebars**, left and right, each holding one panel at a time.

One group of keys moves between them, opens and closes them, behind two
doors, `C-w` and `Space w`, with the same letters after either, as in helix.

## Region keys

| Key | Action |
| --- | --- |
| `C-w w` | go to the next open region: the windows in order, then the left sidebar, then the right |
| `C-w h` `C-w j` `C-w k` `C-w l` | go to the region in that direction, if there is one |
| `C-w v` | open a window beside this one and go there |
| `C-w s` | open a window below this one and go there |
| `C-w n s` `C-w n v` | open a blank window below or beside this one and go there |
| `C-w e` `C-w i` | open or close the left / right sidebar; the keys stay where they are |
| `C-w E` `C-w I` | open the left / right sidebar and go into it |
| `C-w q` | close the region you are in; in the last window it is `:q` |
| `C-w o` | keep only this window; close every other window and both sidebars |
| `C-w t` | turn the split this window is in: beside becomes below, below becomes beside |
| `C-w H` `C-w J` `C-w K` `C-w L` | swap this window with the one in that direction; the keys stay in this one |
| `C-w f` `C-w F` | open the file under the cursor, as `gf` does, in a new window below or beside |
| `C-w +` `C-w -` | make this window a row taller / shorter; with a count, that many rows |
| `C-w >` `C-w <` | make this window a column wider / narrower; with a count, that many columns |
| `C-w _` `C-w \|` | make this window as tall / as wide as its neighbours allow; with a count, that many rows / columns |
| `C-w =` | share every row and column of windows equally again |
| `C-w m` | zoom this window over the whole text area, or bring the others back |

`Ctrl` may stay held: `C-w C-w` is `C-w w`, and so on. The arrow keys work in
place of `h` `j` `k` `l`. Going never opens: `C-w w` and the direction keys
move only among open regions. `C-w E` and `C-w I` never close a sidebar.

## Windows

A new window opens on the file and place you are at, and takes the keys.
`:open`, the file picker, the Explorer and the Buffers panel change the file
in the window you are in and no other.

```
C-w v                  a window beside this one
C-w s                  a window below this one
:vsplit ch2.md         a window beside, with that file in it
:hsplit notes.md       a window below, with that file in it
C-w n s, :hsplit-new   a blank window below, on a new empty buffer
C-w n v, :vsplit-new   a blank window beside, on a new empty buffer
```

A new window opens below or to the right of this one under either keymap
(see [What follows your keymap](../reference/keymaps-and-yumete.md)). With the
vim key preset `C-w n` (or `C-w C-n`) opens the blank window at once, below.
`C-w t`, `C-w F` and `C-w H` `J` `K` `L` are vim's, and these are added:

| Key | Action |
| --- | --- |
| `C-w W` | go to the region before this one, wrapping |
| `C-w t` `C-w b` | go to the first / last window |
| `C-w p` | go to the window you were in before |
| *N* `C-w w`, *N* `C-w W` | go to window *N* |
| `C-w x` | trade places with the next window of this row or column (from the last, the one before; *N* `C-w x`, the *N*th); the keys stay at that place on the screen |
| `C-w r` `C-w R` | move the windows of this row or column one place on / back; the keys stay with this window. Not when one of them is split the other way |
| `C-w H` `C-w J` `C-w K` `C-w L` | move this window to that edge of the screen, taking the whole of it |
| `C-w c` | close the region you are in, but never the last window; *N* `C-w c` closes window *N* |
| `C-w S` `C-w F` | the same as `C-w s` and `C-w f` |
| `C-w ^` | open the file before this one in a new window below |
| `C-w :` | the command line |

*N* can follow `C-w` as well: `C-w 3 w` is `3 C-w w`. The keys read it as
vim's do: `h` `j` `k` `l` go *N* windows that way, stopping at the last;
`s` `v` `n` make the new window *N* rows high or *N* columns wide; `w` `W`
go to window *N*, `q` `c` close it and `o` keeps only it, the last window
when there are fewer; `x` trades places with it; `r` `R` turn the windows
*N* places; and the size keys take *N* cells. `t`, `b` and `p` take no
count, as in vim.

vim's size keys (`=` `+` `-` `<` `>` `_` `|`) are in the first table, since
they are the same under both keymaps (see [Sizes](#sizes)). Its tab,
preview-window and tag keys are not there.

"Beside" and "below" are positions, not directions: on a vertical page they
still mean side by side and under. A window opened beside goes to the right,
on a vertical page too; a preview
always opens on the right, and switching the layout never moves a window. A
click in a window, a preview too, gives it the keys. In helix's `␣wn` group,
`h` `j` `k` `l` open a blank window on that side, and `H` `J` `K` `L` open one
with the buffer picker in it.

As in vim and helix, windows share the room equally until you size one
([Sizes](#sizes)), and you may split until a window would be too narrow for
its text. Closing a window ([Saving and quitting](./files.md#saving-and-quitting))
sends the keys back to the window you were in before, as in VS Code and tmux,
or, if that one has closed too, to the window that takes the room, as in vim.
A window showing a preview is a window like any other, so `␣wq` beside one
closes only the window you are in.

The tabs along the top are the open files, one each, whatever the windows
show, and the previews ([Preview in a real typesetter](../writing/page.md#preview-in-a-real-typesetter-preview)).
The file of the window you are in is lit; a file another window shows is
underlined. Two open files of one name show the folders that tell them apart,
`ch01/index.md` and `ch02/index.md`, on the tabs, in `Space b` and in the
buffers sidebar; the status line keeps the bare name. `:bc` closes a file (or
a preview): every window showing it goes back to the file it showed before (a
new window starts with the history of the one it was split from); with none to
go back to, the one you are in shows the next file, and another window
closes.

A window you are not in keeps all of its ink, as in vim and helix;
`[theme] inactive` below 100 dims it. Each window keeps its own scroll, and
long lines fold to its own width. A window showing a table keeps it as a table, with its own scroll and
the cell you left it on ([Tables](../writing/tables.md)). `ye -r` brings the
windows, their sizes and the sidebars back
([Sessions](./files.md#sessions-r-and-resume)).

`:table-find column` ([Tables](../writing/tables.md)) and `:git-show`
([Files](./files.md#git-show)) show their answer in the window next to yours
without moving you, opening one below if there is none.

### Sizes

The size keys are in the [first table](#region-keys), and these commands go
with them:

```
:window-width 40       forty columns; +5 and -5 change it; bare, it says the width
:window-height 12      twelve rows of text; vim's :resize, :res
:window-equal          the same as C-w =
```

These are vim's keys with vim's counts (`5 C-w +`, `40 C-w |`), and they do
the same under the helix keys, where they are an item of the flavour (`window_sizes`; see
[The yumete flavour](../reference/flavor.md)). The count goes before `C-w`;
under the vim keys it can follow it too, `C-w 5 +`, and a count before and one
after multiply, as in vim.

A height is the rows above the window's status line, as in vim:
`:window-height 12` and `12 C-w _` leave twelve rows of text, and the bare
command says the same number. Where a window keeps its top row for the
heading path (`:view-heading-path`), that row is one of the twelve, as vim
counts a window's `winbar`.

The room comes from the next window of the row or column, or from the one
before when the window is the last; shrinking gives the room to the same one.
No window is made smaller than a split would leave it, 8 columns and 2 rows
above its status line, and a window that is itself split keeps room for all
it holds. A change stops there: it does not push further windows along. A
width set on a window that stands in a column changes the whole column's
width, as in vim. `C-w _` and `C-w |` without a count leave every other
window of the row at that smallest size. A size the window already has
changes nothing, and a row nobody has sized stays one.

With the mouse, drag the `│` between two windows side by side, at any row
(the `⣿` at its middle marks it), or the status line of the upper of two
windows one above the other. Only the
two windows either side of the edge change, and the edge beside a column of
windows moves the whole column. A drag that begins in the text is a selection
as always. A double click on an edge shares that row or column equally again.

Sizes are shares of the room, so when the terminal is resized each window
keeps its proportion, and comes back to the same cells when the terminal
does. When the room shrinks — a smaller terminal, a sidebar opened — no
window is drawn under the smallest size while its row can give every window
that much: the larger ones give up the room, and have their shares again when
it is back. A row too small even for that is shared equally. A row nobody has
sized stays equal as windows open and close in it. In a row you have sized, a
split halves only the window you split, and closing a window gives its room
to the window before it (to the next one, for the first), as in vim with
`splitbelow` and `splitright`; so a window split and closed again leaves
every size as it was. Turning a split (`C-w t`) keeps the two sizes, the
smaller drawn at the smallest size where its share would fall short, and
swapping moves the windows and not the sizes.

### Zoom

`C-w m` or `:window-zoom` lays the window you are in over the whole text
area, keeping the layout and every size; the same key brings the others back,
and `:window-zoom on` and `off` say which you want. The zoomed window's status line says which window it is,
as in `zoom 2/3`. With one window there is nothing to zoom.

Going to another window ends the zoom first, and so does anything that
splits, closes, moves or sizes a window, or opens a window of its own. A
command that ends up doing nothing leaves it on: a split there is no room
for, `C-w f` on a line that names no file, a height where no window stands
above or below. Going into a sidebar and back does not end it either. A zoom
is not kept in the session.
`:view-zen` is another thing: it hides the status line, the tabs and the
sidebars and leaves the windows as they are, and the two can be on together.

### Status lines

Every window has its own status line. The window with the keys shows the
whole line: mode, the language-server cell (see
[Language servers](languages.md)), input method, file name, `[+]`, the file's marks,
position, count and code point; with more than one selection it adds `2/5`,
and after `/`, `n` or `N` the match the cursor is in, `[3/17]`. The other
windows show only their file name, `[+]` and `[read-only]`, in faded ink, with
the mode's place left blank so the name stays put as the keys move. Windows
one above another have no rule between them: the upper window's status line
is the boundary. Windows side by side have a `│` between them, running through
the status-line row, with a `⣿` grip at its middle (see [Sizes](#sizes)). `[editor] inactive_status = "rule"` draws the other
windows' lines as a thin rule with the name and `[+]` in it. A sidebar has no
status line; its frame reaches the command line. The command line stays one,
across the screen; its right end shows the keys typed so far, `@q` while a
macro is being recorded, and `[preview]` while a preview server runs.

Resting the mouse on a cell too narrow for what it stands for shows the rest
in a small panel: the file's whole path over the file name, the language
server's command and environment over its cell, a whole message over a cut
one. The same works on a sidebar row cut short, a problem sign in the gutter
or at a line's end, and a mark on the scrollbar. Resting on the input method's
cell in the status line names the scheme, with its series and author when the
scheme file gives them; resting on a change bar, in the gutter or beside a
vertical page's text, shows what those lines said before the change. Any key, a click or a move to
another cell puts the panel away, and it does not come back until the mouse
moves to another cell. `[editor] mouse_hover = false` turns this off, and
`mouse_hover_delay` (500 ms) sets how long the mouse rests first.

The text itself does not answer. With `[editor] mouse_hover_text = true`
(off by default; it needs `mouse` and `mouse_hover` on) the mouse resting on a
word shows beside it what `Space k` would: the wiki entry in prose, the
language server's documentation in code. Nothing moves, and the panel goes
away when the mouse leaves the word.

## Sidebars

The left sidebar holds five panels, and `Tab` steps through them:

| Panel | Shows | Opened with |
| --- | --- | --- |
| Explorer | the project's files, as a tree | `:sidebar-explorer` |
| Buffers | the open files; a changed one is marked `+` | `:sidebar-buffers` |
| Outline | the headings of the current file | `:sidebar-outline` |
| Search | the search panel | `Space /`, `:sidebar-search` |
| Links | the links into and out of the current file (see [Links](../writing/links.md)) | `:links`, `:sidebar-links` |

The right sidebar holds one, [Info](#the-info-panel).

With the mouse, the cell at each end of the tab line opens or closes that
side's sidebar. Its arrow says which way the edge will move: `>` on the left
and `<` on the right open a closed side, and the reverse closes an open one.
The cell is grey when the side is closed, the panel's frame colour when it is
open, and gold when the keys are in it; the cell beside it takes a click too. A
click inside an open sidebar gives it the keys; on a row of a list it moves
the highlight there, and `Enter` opens it. `[editor] sidebar_buttons = false` takes
the blocks away; there are none while the tab line is hidden. A sidebar opened
again, by its block or by `C-w e` and `C-w i`, shows the panel it was closed on.

Each panel's command opens it, and closes it when it is already showing;
`on` and `off` after it say which you want. The five on the left take the keys
when they open. `:sidebar-info` opens the right
sidebar and leaves the keys in the text, as `C-w i` does; `C-w I` moves into
it. `Space e` and `Space f` are pickers, not the Explorer panel; see
[Pickers](./search.md#pickers).

### Keys in a sidebar

A sidebar with the keys lists them on the command line (the status line,
with `command_line = false`).

| Key | Action |
| --- | --- |
| `j` `k` | down / up a row |
| `J` `K` | down / up twelve rows (also `PageDown` `PageUp`) |
| `g` `G` | the first / last row |
| `h` | fold a folder or heading |
| `l` `Enter` | open: a folder, a file, a heading, a buffer |
| `Tab` `S-Tab` | the next / previous panel on this side |
| `w` | make this sidebar wider, one step |
| `q` | give the keys back to the text; the sidebar stays open |
| `C-w` | the region keys, as in the text |
| `:` `Space` | the command line and the `Space` menu, as in the text |

`C-w w` also leaves without closing; `C-w q`, `C-w e` or `C-w i` closes it.
`Esc` does not close a sidebar: it leaves a box you are typing in. `Enter` on
a file or a heading takes you there and gives the keys back to the text.

### The frame

A sidebar that has the keys is framed in a double gold line, one that does
not in a thin grey one. The panel's name is on the top edge. When a side
holds more than one panel, the bottom edge lists them in the order `Tab`
walks, for example `Tab Explorer>Buffers>Outline>Search`.

### Width

`w` in a sidebar steps its width through five sizes: 1/10, 2/10, 3/10, 4/10
and 5/10 of the window, then back to 1/10. The default is 3/10. The status line
shows the fraction after each press.

With the mouse, drag the sidebar's inner border, marked `⣿`. The width jumps
between the same five steps as you drag, to the one that would come out
nearest; it stops at 1/10 and never closes the sidebar.

The width belongs to the side, not to the panel, and outlasts `Tab` and
closing the sidebar.

The text always keeps at least a third of the window, and never less than 24
columns. When both sidebars are open on a small window they shrink together
to make room; they grow back to the width you chose when the window widens.
A window narrower than 36 columns has no room for a sidebar at all.

## The outline

`:sidebar-outline` (or `:outline`, `:ou`) opens the outline in the sidebar,
and closes it again. `:sidebar-outline-level 2` lists headings down to level 2
only, `:sidebar-outline-level 0` closes the outline, and
`:sidebar-outline-level` on its own says whether it is open, how deep it lists
and how many headings that is. To jump to a heading
without opening a sidebar, `Space s` lists the same headings in a picker
(see [Pickers](./search.md#pickers)).

The outline lists Markdown headings (`#` followed by a space) and Typst
headings (`=`). In a text file it shows at the right edge how much each heading's
section holds, its subsections included. `h` hides the headings under a heading and `l`
shows them again; `h` on a heading with nothing under it does this to its parent.
These fold the list, not the page; a section folded on the page has dots to its
count (see [Folds](../reference/folds.md#in-the-outline)). In
a Typst file, the outline also reads the files the document `#include`s, and
`Enter` on one of their headings opens that file.

## The heading path

`:view-heading-path` (or `[editor] heading_path = true`) keeps the top row of
each Markdown or Typst window for the path of the heading the cursor is under:
the headings above the cursor's line, the outermost first, with `›` between
them.

```
 第二卷 霧中… › 第七章 守燈… › 第3節 潮水退去以後留在灘上的東西
```

It is always one row, so the text under it does not move as the cursor crosses
a heading; before the first heading the row is blank. A path wider than the
window is shortened in this order: the levels above the innermost are cut on
their right with `…`, the longest first, to no less than eight cells; then the
levels between the first and the innermost become a single `…`; then the first
goes too; and last the innermost itself is cut on its right. Headings keep
their beginning, where 「第3節」 is.

The levels above the innermost are drawn quietly and the innermost in the
colour of its heading level. A click on a heading in the row goes to it (`C-o`
comes back), and the pointer resting on a piece that was cut shows it whole.
Each window of a split has its own row for its own cursor, and a vertical
window writes it across its top as it writes its status line. Previews, zen
(`:view-zen`), a two-column comparison and windows of plain text or code have
no such row. It is off by default; the session keeps it once you turn it on.

## The Info panel

Info shows one kind of answer at a time about what is under the cursor, and
its title says which:

| Kind | Float | Sidebar |
| --- | --- | --- |
| character info: code point, Unicode name, UTF-8 bytes, block; for a Chinese character also its decomposition and readings | `Space n` or `:character-info` (`:char`) | `Space N` |
| documentation from the language server; on writing, the wiki entry | `Space k` | `Space K` |
| diagnostics | `Space l` | `Space L` |
| the change here: what this block was before | `Space x` | `Space X` |
| the record (table row details) | `Space i` | `Space I` |
| the wiki entry for the name under the cursor | | `:sidebar-info` |

None of these take the keys. `C-w w` walks into the sidebar, where `j` `k`
`J` `K` `g` `G` scroll it. In the change view, `u` puts
back what the block was before and `y` copies the old text. In the character
info, `y` copies the whole answer as text, both in the popup and in the sidebar.
Documentation, diagnostics, a change or a wiki entry too long for the sidebar
also scrolls from the text with `PageUp`, `PageDown`, `C-u` and `C-d`, as a
float does, and the command line names those keys while they scroll it.

A character info answer goes away when the cursor leaves the character.

## Related

- [Search and pickers](./search.md): the search panel in detail.
- [Files, saving and changes](./files.md): `:git-show`, `:diff` and the change
  bar.
- [Keymap](../reference/keymap.md): every key.
