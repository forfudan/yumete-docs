# Search and pickers

yumete has four ways to find things, from small to large:

| Keys | Where it looks | What you get |
| --- | --- | --- |
| `/` `?` | this file | one match at a time, with `n` and `N` |
| `g/` | this file | the word under the cursor, without typing it |
| `Space /` | this file, the open buffers, a directory or the project | a panel listing every match, with find and replace |
| `Space f` `Space e` `Space b` `Space g` | file names, folders, open buffers, changed files | a picker that opens what you choose |

Searches can treat simplified and traditional characters as one (書 finds
书), and full pinyin can find the characters it spells (`shuzhai` finds 書齋):
see [Chinese in a search](#chinese-in-a-search).

## Searching in the file: `/`

| Key | Action |
| --- | --- |
| `/` | search forwards |
| `?` | search backwards |
| `n` `N` | next / previous match |
| `g/` | search for the selection, or the word under the cursor |
| `*` | helix keymap: put the selection in the search register (`n` then finds it) |

The `search:` prompt takes the input method. `Enter` jumps to the first
match after the cursor and selects it, so `c` right after a search changes
the word you found.

While the cursor stands in the match, the status line counts it, `[3/17]`,
the other matches on the screen get a faint ground, as in the `Space /`
panel, and the scrollbar, where there is one, marks their lines. All three
go when the cursor leaves the match or the text changes; `n` and `N` bring
them back.

The pattern is a regular expression (`/第.+章`); escape `.` `*` `(` `[` and
the like with `\`. As in vim, `\zs` and `\ze` mark where the match starts and
ends: `/第\zs.+\ze章` finds only what stands between 第 and 章.

The last pattern waits on an empty prompt in grey: `Enter` searches for it
again, and `Tab` or `→` turns it into text you can edit.
Under the vim keymap a search takes vim's offsets after a second `/` (`?`
for `?`): `/pat/e` lands on the match's last character, `/pat/e+1` one past
it, `/pat/s-1` one before its start (`b` is `s`), `/pat/+2` two lines down at
the line's start. `n` and `N` keep the offset; an empty `/` line keeps it too,
and `//`, a pattern alone or `*` drop it. Write a `/` in the pattern as `\/`.
After an operator, `e` takes the character it lands on and a line offset takes
whole lines.

`C-p` and `C-n` (or `Up` and `Down`) walk your search history. It is kept
across sessions, as the `:` lines are, the last thousand of each, in
`history.txt` in yumete's data folder; `--private` keeps none.

### Case

Smart case, as in helix: a pattern with no capital letters ignores case; one
capital makes case count. `(?-i)` at the start turns it around once. To turn
it off for good:

```toml
[editor]
smart_case = false
```

### Searching for the word you are on

`g/` jumps to the next place the selection, or the word under the cursor,
appears. The text is taken as it stands, so brackets and dots need no
escaping. Under the helix keymap, `*` is helix's: word boundaries are added
when the selection is a whole word (`A-*` without them).

### Seeing where the selection appears again

With `selection_highlight` on (`:set selection_highlight`, or
`selection_highlight = true` under `[editor]`), every other place on the
screen where the selected text appears gets the faint ground of the search
panel's other matches. It is plain text matching: selecting 中国 also lights
the 中国 in 中国人. A selection of only blanks, one that spans
lines, or one longer than 200 characters lights nothing. With several
selections, the primary one's text is used.

`selection_highlight_case` decides Latin letters: `respect` (the default)
matches case, `ignore` does not, and `by_place` matches case in code and
fenced code blocks but not in prose or comments. `selection_highlight_glyphs`
lights simplified and traditional forms as one (書 lights 书), whatever the
search panel's switch says.

## Chinese in a search

Two kinds of matching are added on top of the plain text, each on or off on
its own.

**Glyphs (繁簡).** A character also matches its other written forms:
simplified, traditional, and the regional variants. `書齋` finds `书斋`, and
`书斋` finds `書齋`. It is one-sided: a vague character finds more, a precise
one stays precise. `发` stands for both 發 and 髮, so it finds both; `發` does
not find 髮.

In a regex only the characters typed plainly are folded, so `書.*齋` still
means "書, anything, 齋"; a negated class excludes more than you typed:
`[^書]` also refuses 书. Turn glyph matching off for the exact class.

**Pinyin.** A run of Latin letters also finds the characters it spells.
`shuzhai` finds 書齋 and 书斋. Every syllable must be spelled in full: `sz`
and `shuzh` find nothing. Every reading of a character counts, so both
`chang` and `zhang` find 長. Letters and characters can be mixed:
`zhongguo很大`, `zhong国` and `中guo` all find 中國很大. The plain-text match
still runs, so `hello` keeps finding `hello`.

Where each kind is used:

| Where | Glyphs | Pinyin |
| --- | --- | --- |
| `/` and `?` | off until you press `A-j` | off until you press `A-j` |
| `:s` | the `j` flag | the `y` flag |
| the search panel | on (row `2`) | on (row `2`) |
| the file picker | on | on |
| `ye --grep` | on | on |

On the `/` prompt, `A-j` turns both on together, the prompt reads
`wide search:` instead of `search:`, and it stays as you left it.

## The search panel: `Space /`

`Space /` opens the search panel in the left sidebar.

```
╔Search══════════════════1/2═╗
║  Search: shuzhai           ║
║1 case [smart]              ║
║2 Chinese [glyphs+pinyin]   ║
║3 matching [literal]        ║
║4 whole word [ ]            ║
║5 replace [off]             ║
║6 In: this file             ║
╠════════════════════════════╣
║3  他走進書齋，看見桌上的書…║
║5  书斋裏很安靜。           ║
╚Tab Explorer>Buffers>Outlin…╝
```

The panel opens with the keys in the search box. A selection longer than one
character is searched for at once; otherwise your last search waits in grey,
and `Enter` runs it again. In "this file" the list updates as you type; the
wider scopes wait for `Enter`, and the top right corner says
`Enter to search` until then.

### Keys in the panel

While you type in a box:

| Key | Action |
| --- | --- |
| `Enter` | search, then leave the box (you stay in the panel) |
| `Down` `Up` | next / previous box |
| `Esc` | leave the box; what you typed stays |

Out of the box:

| Key | Action |
| --- | --- |
| `j` `k` | walk the boxes, then the results; on a result, the text follows |
| `h` `l` | move inside a box; on the results, fold or open a file |
| `i` `a` `I` `A` | start typing in this box |
| `d` `D` `c` `C` | delete in the box, as in the text |
| `/` | back to the search box |
| `1` to `7` | flip that row's switch |
| `Enter` | search again; on a result, go there |
| `w` | make the sidebar wider or narrower |
| `q` | give the keys back to the text, leaving the panel open |
| `Tab` | the next view in this sidebar |

`Enter` on a result hands the keys to the text. Once you edit the text the
list is out of date, and `Enter` searches again before it jumps.

### The switches

Press a row's number to step it to the next state.

| Key | Row | States (first is the default) |
| --- | --- | --- |
| `1` | case | `smart`, `match`, `ignore` |
| `2` | Chinese | `glyphs+pinyin`, `glyphs`, `pinyin`, off |
| `3` | matching | `literal`, `regex`, `fuzzy` |
| `4` | whole word | off, on |
| `5` | replace | `off`, `as typed`, `keep case` |
| `6` | In | the scope, see below |
| `7` | skip | `hidden+ignored`, `hidden`, `ignored`, `nothing` |

"Whole word" only works on Latin words: with it on, a Chinese search finds
nothing. The switches last until you quit; `[editor] fuzzy_search = true`
starts on fuzzy.

### Fuzzy matching

Fuzzy finds the characters you typed, in order and close together: `他説`
finds 他輕輕地説. The whole match must fit in twice the number of characters
you typed, plus four. This is not the file picker's fuzzy matching, which
ranks short names and ignores case.

Fuzzy is for finding only. Turning replace on sets matching back to literal,
and while replace is on, `3` steps between literal and regex.

### Scopes

The `6` row says where to look. Press `6` (or `h` / `l` while standing on it)
to step around:

| Scope | What it searches | Command |
| --- | --- | --- |
| this file | the buffer in front of you | `:search` (`:s`, `Space /`) |
| open buffers | every open buffer, unnamed ones included | `:search-buffers` (`:sb`) |
| working directory | the directory you started `ye` in; `:cd` moves it | `:search-working` (`:sw`) |
| the project | the nearest folder above with `.yumete`, or else `.git`, `.jj` or `.svn` | `:search-project` (`:sp`) |
| a folder | the folder you name | `:search <folder>` |

The commands take where to look, never what to find: `:search 稿` searches
the folder `稿`. A relative path counts from the working directory. An open
file is searched in its buffer, so unsaved changes are found. The scope does
not follow the cursor into another repository; `:cd` there first.

### Which files: only, except, skip

Scopes that read from disk add three more rows.

| Row | Example | Meaning |
| --- | --- | --- |
| only | `*.md`, `docs/*.py` | search only files that match |
| except | `**/舊稿/*` | never search files that match |
| `7` skip | `[hidden+ignored]` | what is left out |

"only" and "except" take comma-separated globs, written as in `.gitignore`.
"Hidden" is dot-files; "ignored" is what `.gitignore` and `.ignore` name.
Binary files are never searched, and a search stops after five seconds; the
count then ends in `+`.

### Replacing across files

`:replace` (`:r`) opens the same panel with a "replace with" box below the
search box. `:replace-buffers` (`:rb`), `:replace-working` (`:rw`),
`:replace-project` (`:rp`) and `:replace <folder>` choose the scope, as the
search commands do. You can also press `5` in an open panel.

On the results:

| Key | Action |
| --- | --- |
| `j` `k` | step through the matches; the text follows |
| `r` on a match | replace this one |
| `r` on a file's row | replace every match in that file (asks first) |
| `R` | replace every match (asks first when more than one file is involved) |
| `u` | undo the last replacement, in every file it touched (asks) |

Standing on a match, a preview under the list shows the line after the
change, what goes out struck through and what comes in in green. Nothing is
written to disk: each file is changed in a buffer, and `:wa` saves them all. `u` in the panel takes the whole run back, except
in a file you have typed in since, which it leaves alone and names.

`keep case` (the third state of `5`) follows the case of what it replaces:
`server` → `daemon` turns `SERVER_DEBUG` into `DAEMON_DEBUG`. Capture groups
such as `$1` work only with matching set to regex. A replacement that would
change the number of cells in a table row is refused; `:replace!` does it
anyway.

## Substitute: `:s`

`:s/find/replace/` changes the lines the selection covers; `:%s` changes the
whole file. With a slash, `:s` is substitute; without one, it opens the search
panel.

Ranges are vim's: `:1,40s` (also `:1-40s`), `:.,$s`, marks (`:'a,'bs`),
blanks around the `,`, an end left out is the cursor's line (`:2,s`, `:,3s`),
`+N` after an address counts that many lines below it (`:.,+2s`, `:'a+1d`,
`:3+1d`), a bare `+N` from the cursor's line (`:+1,+3d`), and a `+` alone one,
line 0 is the first, and of more than two ends the last two count
(`:1,5,9s` is `:5,9s`). `-N` is not read there, since `1-40` is the first
line to the fortieth, and a range that begins with one (`:-3,2d`) says so.
After `.`, `$` or a mark a `-N` is refused the same way, where vim counts
back: on line 4, vim's `:.-1,.s/a/X/` changes lines 3 and 4, and yumete
changes nothing and says so; write `:3,4s/a/X/` or `:.,+1s/a/X/` from line 3.
A bare address is vim's either way: `:.-1` and `:$-1` go to those lines. A range written backwards (`:4,2s`) asks before it
runs: `y` swaps the ends, `n` runs nothing; `:sort`, `:normal`, `:read`, `:put` and `:delete` ask the same.
Under vim a bare `:7,3` goes to line 3 without asking, and `:7,3|…` is
refused and nothing after the `|` runs.

`:s//new/` takes the last pattern searched for, and under vim a `:s` pattern
is what `n` looks for next.

| Flag | Meaning |
| --- | --- |
| `g` | every match on a line, not just the first |
| `i` | ignore case |
| `c` | ask at each match: `y` yes, `n` no, `a` all the rest, `l` this one then stop, `q` stop |
| `n` | count the matches, change nothing |
| `f` | the pattern and replacement are literal text |
| `j` | glyph matching (繁簡) |
| `y` | pinyin matching |
| `t` | allow a change that breaks a table row |

The separator is whatever follows `s`, so `:s#2024/01#2025/02#` needs no
escaping. In the replacement, `$1` is the first capture group, `\r` a
line break and `$$` a dollar sign; as in vim, `\n` there puts a NUL. Under
the vim keymap, `&` and `\0` are the whole match, `\1` to `\9` the groups,
`~` the previous replacement, and `\&` and `\~` the plain characters. In the
pattern, `\n` matches a line break, so `:%s/,\n/, /` joins lines that end
in a comma. One `u` undoes a whole substitution.

## Pickers

A picker opens in the middle of the screen, a list on the left and a preview
on the right, and typing narrows the list (to walk it with letters instead,
see [Walking a picker with keys](#walking-a-picker-with-keys-picker-browse)).

| Key | Picker |
| --- | --- |
| `Space f` | files under the project |
| `Space F` | files under the working directory |
| `Space e` | browse folders, starting at the project |
| `Space E` | browse folders, starting at this file's folder |
| `Space b` | open buffers |
| `Space g` | changed files: what git reports, and the buffers with unsaved changes (`:git-changed <commit>` lists every file changed since that commit) |
| `Space B` | the files changed since the commit compared last; before one is, this branch's commits to choose from (`:git-changed`) |
| `Space s` | the symbols of this file |
| `Space S` | the symbols of the project |
| `Space d` | the diagnostics of this file |
| `Space D` | the diagnostics of the project |
| `Space v` | this file's earlier versions, each by what it changed (`:history-changes`) |
| `Space V` | the same list, each version against what you have now (`:history-diff`; `:history` reads the version itself) |

`:open` with no file name opens the file picker too.

| Key | Action |
| --- | --- |
| typing | narrow the list |
| `Tab` `S-Tab` | down / up (also `C-n` `C-p`, `Down` `Up`) |
| `PageDown` `PageUp` | a page at a time |
| `A-h` | step what is skipped: hidden + ignored, hidden, ignored, nothing |
| `A-p` | in `:history`: the next reading of the list (the version, against now, its own change) |
| `A-r` | in `:history`: put the highlighted version back into the buffer |
| `Enter` | open |
| `A-Enter` | open, and keep the picker with its query |
| `C-s` `C-v` | open in a split below / beside |
| `A-t` | in `:git-changed`'s commits: on a split point, count from that branch's tip |
| `C-o` | in a list of files changed since a commit: back to the commits |
| `C-t` | hide or show the preview |
| `C-f` `C-b` | the preview, a page down / up |
| `Esc` `C-c` | close |

The file picker matches loosely: the letters you type must appear in order,
so `ch63` finds `卷三/ch63.md`. It reads pinyin too, and digits and
characters mix: `di120` finds `第120章.md`. The matched characters are drawn
in gold. Before you type, files you opened this session come first, then the
rest in path order. A file that is already open is previewed from its buffer.

The preview shows the head of the highlighted entry; `C-f` and `C-b` page it
through the rest, stopping at the last rows and at the head, and another entry
starts at its own head. A preview that opens at a line (a symbol, a
reference) shows the rows around it, and pages on from there, down or up,
through the whole file. The hint row names the two keys only where the preview has more
rows than its pane; a window too narrow for the pane, or a pane hidden with
`C-t`, has none to page. A file over 1 MB is previewed as plain text, without
colours, and a line too long for any pane is shown as several rows.

With the mouse on, the wheel scrolls the preview or moves the highlight in
the list, stopping at the first and the last entry, and does nothing elsewhere while a picker is open. The `::` command
list has no preview: there `C-f` and `C-b` are whatever `[keys.prompt]` makes
of them. A `+` before a name means the file has unsaved changes.

`Space g` lists every file git reports as changed in the repository you are
working in, with a letter before each: `M` modified, `A` added, `D`
deleted, `R` renamed, `U` untracked, `C` in conflict. The letter is green
when the whole change is staged, gold when some of it is not, and red for a
conflict. Staged files are listed too. Open buffers with unsaved changes
are added with their `+`, even when git sees nothing changed in the file.
Outside a git repository it lists only the unsaved buffers. Git is asked
once each time the picker opens; the other pickers show only the `+`.

The symbol pickers ask the language server, as helix does: `Space s` lists
this file's symbols as kind, name and what they sit in; `Space S` adds the
file, and asks the server again as you type. Where no server serves the file,
`Space s` lists the file's outline instead (its headings, or the functions
and classes of code), and `Space S` the headings of every Markdown and Typst
file in the project, each with the heading above it. The diagnostics
pickers list severity, source, code and message, with the file in the
project one, the worst first on each line. `Enter` goes to the place.

`Space e` shows one folder at a time, folders first, with `../` at the top;
`Enter` on a folder opens it in the same picker, and the preview shows what a
folder holds. Unlike `Space f`, it shows hidden and ignored files at first,
as helix's explorer does; `A-h` steps what is
skipped, and the choice lasts as you move between folders.

### Walking a picker with keys: `picker_browse` {#walking-a-picker-with-keys-picker-browse}

To walk a picker's list rather than type into it:

```toml
[editor]
picker_browse = true
```

Every picker then opens with the keys on its list, and nothing is typed
until you open the filter line. `:set picker_browse` flips it for this run.
The `::` command list is still typed into.

| Key, on the list | Action |
| --- | --- |
| `j` `k` | down / up (also the arrows, and `Tab` `S-Tab`) |
| `g` `G` | the first / the last entry |
| `/` | open the filter line, on the filter in force if there is one |
| `c` | open the filter line empty, for a new filter |
| `x` | clear the filter: the list is whole again |
| `Enter` | open the entry |
| `l` | on a folder: go into it. On a file, and on `../`: nothing |
| `h` | the folder above, with the highlight on the folder you left |
| `J` `K` | the preview, a page down / up |
| `v` `V` | the highlighted file's history, as `Space v` and `Space V` are this file's |
| `d` | move the highlighted file or folder to the trash, after asking |
| `a` | make a file beside it, or a folder for a name ending in `/` |
| `r` | rename it |
| `Esc` `q` | close the picker |

`h` and `l` do something only in `Space e`, the picker that has folders, and
the hint row names each only where it does. The picker's other keys work on
the list as well: `C-s` `C-v`, `A-Enter`, `A-h`, `A-p`, `A-r`, `C-t`, `C-f`
`C-b`. A letter that is not bound does nothing.

`/` puts `Filter:` on the command line, with the caret there; typing narrows
the list as it does with the switch off. The list does not move, and nothing
covers it but the input method's candidates. While you type, the picker's key
hints give way to the line, whose right end names what `Enter` and `Esc` do,
followed by the 中/英 tag as on a `/` line. `Enter` keeps the filter; `Esc`
puts back the filter in force before (none, if the list was whole) with the
entry that was highlighted. Both go back to the list, and neither closes the
picker: one `Esc` or `q` on the list does, filter or not. While a code is half typed on the line, `Esc` or `C-c` first puts the
code away; the next press goes back to the list. With `command_line = false`
the filter line is the status line, as a `:` or `/` is then.

A filter in force is said on the count row: `filter: this · 3/12 · x clears`,
the filter's words in the text's ink and the rest dim; the count is the
highlighted row and the rows the filter leaves, and the key named is the one
that clears it as you have it bound. In a narrow picker the hint goes first,
then the filter's words are shortened; the count stays. `/` opens the line
with the caret at the filter's end.

The input method does not compose while the keys are on the list, since it
would take `j` and `k`. On the filter line it composes as usual, so a
Chinese file name is typed there.

`v` and `V` open the highlighted file and list its history, as the history
commands do with a path ([Local history](./files.md#local-history)); a file
with no history at all is said, nothing changes, and the picker stays open.

`d`, `a` and `r` work where the picker's rows are files and folders on disk:
`Space f`, `Space e`, the recent files and `Space g`. `d` is
[`:file-trash`](./files.md#saving-and-quitting), asked first in a panel that
names the file, or the folder and how many entries are in it, and says when it
is a link. Only `y` goes on; every other key, `Enter` and `Esc` among them,
keeps the file. The trash is the Trash on macOS, the freedesktop trash on
Linux and the Recycle Bin on Windows; on a system with none, such as Termux,
nothing is deleted.

`a` opens a line with the folder the new entry goes into already written
(the folder `Space e` stands in, or the highlighted file's); folders on the
way are made. `r` opens a line with the entry's name and the caret before its
extension. Both lines take the input method. `r` never replaces anything: a name
that is taken, by a file or by a folder, is refused; a change of case alone
renames. A renamed file that is open keeps its buffer under the new name; a
folder with an open file in it is not renamed. `../`, the working directory
and the folders above it are neither trashed nor renamed.

After each, the list is changed where it stands, the query and the
highlight kept. In `Space f` and `Space e` the entry made or renamed is
highlighted. In the recent files and `Space g`, which list files rather than
a folder, a renamed row is renamed in place and highlighted, a trashed row
goes, and a new file is not added. A walk of `Space f` still filling does
not bring a trashed or renamed row back.

The list's keys are a table of their own, `[keys.picker_list]`, read before
any default, then `[keys.picker]`, then the lines that follow you from Normal
mode. A key bound on the list to
one of the three history commands, with no path, is handed the file under
the highlight; any other command line runs as it would from the `:` line.

A one-key line of your `[keys.normal]` that names a command the list has
follows you onto it, as it does into a sidebar: with `n = "move_line_down"`
there, `n` walks the list too. Such a line never takes `Enter`, `Esc`,
`C-c`, `q` or `/`, so the list can always be opened from, filtered and
closed. `[keys] inherit = false` turns the following off.

```toml
[keys.picker_list]
n = "move_line_down"        # Colemak: n e for j k
e = "move_line_up"
H = ":history"              # the highlighted file's history, read as itself
s = "filter_entries"        # a second key for the filter line
```

With the switch off, a picker's keys run as they always did: a
`"C-y" = ":history-changes"` in `[keys.picker]` lists the history of the
file you are in, not of the one the highlight is on.

## From the shell: `ye --grep`

The search panel, from the command line, with pinyin and 繁簡 on:

```
$ ye --grep shuzhai
ch1.md
3:4:他走進書齋，看見桌上的書。

ch2.md
3:1:书斋裏很安靜。
```

On a terminal, hits are grouped under their file, as `rg` prints them; in a
pipe each hit is one line, `file:line:column:text`. `--heading` and
`--no-heading` choose one. The text is sixty characters either side of the
match. The exit code is 0 if anything was found, 1 if nothing was, and 2
if the pattern was wrong.

`ye --files` finds file names the way `Space f` does:

```
$ ye --files di120
卷一/第120章.md
```

Both search the current directory. Name a directory or a file to search that
instead, or pass `--project` to search from the project root.

`--open` (`-O`) opens the editor on the answer instead of printing it:
`--grep` with the panel already run, `--files` with the picker already
filtered. `-G` is short for `--grep`, and short names string together:

```
$ ye -GO zhongguo
```

The search word is always its own argument (`-G zhongguo`, not `-Gzhongguo`).

The other switches carry `rg`'s names: `--ignore-case`, `--case-sensitive`,
`--word`, `--regex`, `--fixed` (the default), `--fuzzy`, `--hidden` (`-.`),
`--no-ignore` (`-u`; `-uu` adds the dot-files), `--glob=`, `--exclude=` and
`--color=`, plus `--chinese=both|glyphs|pinyin|off`. `--files` takes only
`--hidden`, `--no-ignore`, `--glob=`, `--exclude=` and `--project`.
`ye --help` lists everything.

For fzf's preview pane, `ye --ansi --shot=WxH FILE` prints the file as yumete
lays it out, in the theme's colours, with no status line or other bars:

```
$ fzf --preview 'ye --ansi --shot=${FZF_PREVIEW_COLUMNS}x${FZF_PREVIEW_LINES} {}'
```
