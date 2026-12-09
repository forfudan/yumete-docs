# Files, saving and changes

## Saving and quitting

| Command | Action |
| --- | --- |
| `:write` (`:w`) | save this file |
| `:w <path>` | write a copy to `<path>`; you keep editing this file |
| `:write-as <path>` | save under a new name and edit that one |
| `:file-rename <path>` (`:mv`) | rename or move this file on disk and keep editing it; `!` replaces an existing file |
| `:file-trash [path]` | move this file, or the path given, to the trash |
| `:file-new <path>` | make an empty file, or a folder for a path ending in `/` |
| `:write-all` (`:wa`) | save every file that changed |
| `:write-if-changed` (`:update`, `:up`) | save only if changed |
| `:write-quit` (`:wq`) | save, then quit |
| `:exit` (`:x`, `:xit`) | save only if changed, then quit |
| `:write-quit-all` (`:wqa`, `:xa`) | save every file that changed, then quit |
| `:quit` (`:q`) | close this region; in the last window, quit |
| `:quit-window` (`:close`) | close this region, but never the last window |
| `:quit-others` (`:only`) | keep this window; close the other windows and the sidebars |
| `:quit-all` (`:qa`) | quit |
| `:quit-error` (`:cquit`, `:cq`) | quit with exit status 1, or the one given (`:cq 2`); git takes it as "abort the commit". **It discards every unsaved change without asking**, as vim's does |
| `:buffer-close` (`:bc`) | close this file; the windows stay |

`:mv` reads a relative name from the file's own folder, so `:mv 第二章.md`
renames it where it lies. Folders that do not exist are made, and naming an
existing folder (or ending the name with `/`) moves the file into it under its
own name. `:mv!` never replaces a file open in another tab. Unsaved changes
stay unsaved; the recovery copy, the local history and the recent-files list
follow the new name; links to the file from other files are not changed.

`:file-trash` reads a path from the working directory, with `..` taken as the
folder above (`:file-trash a/b/..` trashes `a`). A link goes as the link; what
it points to stays. It never deletes for good: on a system with no trash it
refuses. A file open with unsaved changes is refused, a file open with none is
closed, and the working directory, or a folder holding it, is never trashed.
`:file-new` makes the folders above the path too; it does not open the file,
and an existing path is refused. In a picker with `picker_browse` on, `d`, `a`
and `r` run these on the highlighted entry
([Walking a picker with keys](./search.md#walking-a-picker-with-keys-picker-browse)).

As in helix and vim, the tabs along the top are the open files, and with the
window split `:q`, `:q!`, `:wq` and `:x` close only the window you are in; the
file stays open with its changes. In the last window they quit the editor. A
window showing a preview counts as a
window, a sidebar does not. In a sidebar `:x` and `ZZ` close the sidebar and
`:wq` refuses.

Quitting with a file unsaved, in any tab, stops and shows that file; a `!`
after `:q` or `:qa` throws the changes away. A file is unsaved when writing it
would produce other bytes than it had when last read or saved; a change made
to the file outside yumete does not count either way.

A file you cannot write opens read-only, with `[read-only]` on the status
line, so you find out before you type: one nobody may write (`chmod 444`), one
you may not, such as another user's, and one you may write in a folder
where you may not create files. `:readonly off` unlocks it for typing; the save is still
refused, except for the last kind, which is then saved in place. A file that
does not exist yet opens unlocked. `:reload` asks the disk again and unlocks a
file made writable since (`chmod u+w`), unless you set the lock yourself with
`:readonly`.

`:w` always writes, even when nothing changed, and so moves the file's
modification time. `:x` and `:up` write nothing then and say
`unchanged; nothing written`; given a path, `:x <path>` always writes.

### What a save writes

Files are read and written as UTF-8; a byte-order mark at the start is kept
out of the text you edit, and saving puts it back. A file in GB18030 (which
also reads GBK and GB2312), Big5 (HKSCS characters included), Shift-JIS,
EUC-JP or EUC-KR is opened in it and saved back in it, and so is one that
starts with a UTF-16 byte-order mark, such as one saved as "Unicode" in
Windows Notepad, mark included. A few rare byte forms, such as the NEC and
IBM duplicates in Shift-JIS and EUC-JP, are written back in their standard
form.

The encoding is told from the bytes. EUC-JP and EUC-KR are recognised only in
a file long enough to be sure. When a file is too short to be sure, a picker
lists the encodings that read it (EUC-JP and EUC-KR after the Chinese and
Japanese ones), each previewed as the file would read, and the one you choose
is remembered for that file; saving keeps the memory, and a file changed
elsewhere, or one that now reads as UTF-8, is asked about again. The status
line names a file's encoding, as `[Big5]`, and `[CRLF]` for CRLF line ends;
`:info` lists both.

`:open ++enc=big5 file` names the encoding outright, and `:open ++enc=big5`
with no file reads the current one again in it. `ye --encoding=big5 file`
answers the picker in advance: it is used only for files that cannot be told.

`:encoding` says what the file is saved in, and `:encoding utf-8` (or
`gb18030`, `big5`, `shift-jis`, `euc-jp`, `euc-kr`, `utf-16le`, `utf-16be`)
changes it from the next save on. A character the encoding cannot hold, such
as 简 in a Big5 file, stops the save before the disk is touched, and a window
says where the first one is: `u` saves as UTF-8, `w` writes it anyway as
`&#31616;` (the text on screen changes the same way, and `u` brings it back),
and `n` or `Esc` saves nothing. After `:w copy.txt` the answer changes the copy
only; after `:wq` or `:wa`, an answer that saves goes on to quit or to save the
rest.

`:read` and `:diff` read another file as UTF-8 when it is, and in the buffer's
encoding otherwise; the change bar reads the committed copy in the file's
encoding on disk. Other encodings, such as Latin-1 or UTF-16 without a
byte-order mark, are refused.

As in vim and helix, a saved file ends with a line break, in the file's own
line ending, `\r\n` or `\n`; an empty file stays empty, and line endings
already in the file are never rewritten. To write the file back byte for byte
instead:

```toml
[editor]
insert_final_newline = false
```

The row after the final line break shows `~` in the gutter rather than a line
number: the break ends the line above, it does not start a new one. Under the
helix keymap the cursor can stand on that row to start a new paragraph; under
the vim keymap it cannot.

### A save that makes the file much bigger

When a save would leave a file both at least twice as big and more than
256 KB bigger, it stops and asks:

```
safety check

saving would take 《notes.md》 from 25 KB to 1.1 MB — 44.1× as big.

y  save it
d  see what changed
n  cancel
```

`d` opens `:diff` and does not save; `n` or `Esc` cancels. A file's first save
never asks. Every save goes through this check, `:w!`, `:wq`, `:wa` and `:wqa!`
included: the `!` overrides a change made outside, not this question.

## Modelines

A vim modeline in the first or last five lines of a file says how that file
is read, under either keymap:

```text
<!-- vim: set ft=html ts=2 sw=2 et: -->
# vim: ts=4 noet
```

yumete reads both forms, as vim does, and takes five things from them, for
that file only: the file type (`ft`, `syntax`), the tab stop (`ts`), the
indent width (`sw`; `sw=0` is the tab stop), whether Tab types spaces (`et`,
`noet`) and the width `:hard-wrap` fills to (`tw`). Everything else is passed
over without a word, and nothing in one is ever run. A type yumete has no
grammar for, such as `ft=xml`, changes nothing. `--syntax` outranks a
modeline's file type. `[editor] modeline = false` turns them off.

Without a modeline, a file's own lines decide
its indent unit when it is opened, as helix does: the most common step from
one line's indent to the next among the first thousand lines, a TAB counting
double. A Markdown list indented by two gives two spaces, a TAB-indented file
a TAB. `>`, `<`, Tab, Insert `C-t` and `C-d`, and the indent Enter carries
down use it. A file with no clear unit, such as a page of prose, keeps
`[editor] indent_width` and `tab_spaces`.

## EditorConfig

An `.editorconfig` file says how the files in its folder and the folders
below it are indented and saved. yumete reads them when a file is opened, as
helix and Neovim do: the one beside the file, then each one above it, up to
one that says `root = true`. A closer file wins over one further up, and a
later section over an earlier one.

```ini
root = true

[*]
insert_final_newline = true

[*.md]
indent_style = space
indent_size = 2
max_line_length = 80
```

yumete takes these:

- `indent_style`, `indent_size` and `tab_width`: whether Tab types spaces,
  the indent width and the tab stop. `indent_size = tab` is the tab stop,
  and each of the two widths stands in for the other when only one is given.
- `max_line_length`: the width `:hard-wrap` and `gq` fill to; the text width
  of the page and how it wraps are not changed. `off` gives none, so they
  fill as where nothing is said (`:hard-wrap` to `[editor] hard_wrap`), and
  it still takes back a number given further up.
- `insert_final_newline`: `true` adds a line break at the end on saving;
  `false` adds none, and never takes away one the file has.
- `trim_trailing_whitespace`: `true` takes the spaces and tabs off the ends
  of lines when you save ([Trailing whitespace](#trailing-whitespace)).
- `end_of_line` and `charset`, for a new file only. A file with text in it
  keeps its line endings and its encoding.

`unset` takes a value back, and a key with no value after its `=` gives none.
Every other key is passed over without a word. Nothing in the file is ever
run, so it needs no question first. `[editor] editorconfig = false` turns it
off.

What decides a file's indentation and widths, first wins: a setting typed for
the file (`:indent-width`, `:indent-tab`), a modeline, EditorConfig, the
indentation the file itself shows, then your settings. `:reload` reads the
modeline again, and `:reload`, renaming the file and saving it under another
name read EditorConfig again; a typed setting, like a modeline, stays over
EditorConfig on the new name, and gives way at `:reload`. `:info` shows the
indent unit, and says when the file's own indentation chose it; it also shows
what a modeline said, and names the EditorConfig files, what was taken from
them, and any it skipped because it could not read them.

### Trailing whitespace

The trim happens on the saves you type: `:w`, `:wa`, `:wq`, `:x`,
`:write-as` and the rest. A recovery copy, the session and an export are
written as the text stands, so nothing changes while you type. The trim is
one step: `u` after `:w` brings the blanks back. Only a space and a tab count: an ideographic space (U+3000) is a character
of the line and stays, and a CRLF line keeps its line ending. In a
Markdown file two or more spaces at the end of a line are a line break, so
they are cut to two; one space, or blanks with a tab among them, go. Fenced
and indented code blocks are left as they are, and a fence never closed
runs to the end of the file. Front matter is trimmed like any other text.

`:trim` does the same to the current file at once, with or without an
`.editorconfig`, and says how many lines it changed.

## Templates

A template is a plain text file a new file starts from. Keep them in
`templates/` beside your `config.toml` (`~/.config/yumete/templates/`), or
in a project's `.yumete/templates/`; a project's template comes before
yours of the same name. A template's name is its file name.

<div v-pre>

When you open a file by a name that does not exist yet — `ye 第三章.md`,
`:e 夜雨.md`, `:vsplit 夜雨.md` — and there is a template called
`new.` and that file's extension (`new.md` for `第三章.md`), the file starts
with it filled in:

```markdown
# {{title}}

{{cursor}}

<!-- {{date:YYYY年M月D日}} {{time}} -->
```

| Placeholder | Is |
| --- | --- |
| `{{title}}` | the file's name without its extension, as written: `第三章 夜雨` for `第三章 夜雨.md`; empty in a buffer with no name |
| `{{date}}` | today's date, `2026-12-09` |
| `{{date:FORMAT}}` | today's date in `FORMAT`: `YYYY` `YY` `MM` `M` `DD` `D` `HH` `mm` are the year, month, day, hour and minute, and everything else is copied, so `{{date:YYYY年M月D日}}` is `2026年12月9日` |
| `{{time}}` | the time, `21:05` |
| `{{cursor}}` | where the cursor lands, or the top without one; only the first one counts |

Anything else between `{{` and `}}` is left as written, and nothing in a
template is run. The file counts as unchanged, so `:q` asks nothing, and
nothing is written until `:w`. An existing empty file, a buffer with no name,
text piped in with `ye -` and a file a recovery copy brings back are never
filled, nor is a file `:file-new` makes, which is on disk from the start.

`:template <name>` puts a template in at the cursor in any file, in place
of the selection if there is one, as one step `u` takes back. The cursor
lands at `{{cursor}}`, or after what went in. A name without its extension
is enough: `:template new` takes `new.md` in a Markdown file and `new.typ`
in a Typst one when there are both. `:template` alone lists the templates,
a project's marked, with the highlighted one shown beside the list. A
template goes in with the file's line endings, whichever its own are.

</div>

## When the file changes outside

yumete checks the disk every two seconds for a file another program changed.

- **No unsaved changes here:** the new version is read in, and the status
  line says so.
- **Unsaved changes here:** nothing is read. The status line tells you once,
  and the choice is yours.
- **The file was deleted:** nothing is read, and you keep the text you had.

A file whose time changed but whose bytes did not, as after a `touch`, does
not count as changed; a deleted one does. Saving over a file that changed
outside stops:

```
the file changed on disk — `:reload!` takes its version, `:w!` keeps yours
```

| Command | Action |
| --- | --- |
| `:reload` | read the file again; refuses when you have unsaved changes |
| `:reload!` | read the file again and throw away your changes |
| `:reload-all` (`:rla`) | read every open file again; files with unsaved changes are left alone and counted |
| `:reload-all!` | read every open file again and throw away all unsaved changes |
| `:w!` | write your version over the one on disk |

Reading changed files back by itself is on by default. `:reload-auto off`
turns it off for this run and `:reload-auto` alone turns it round. To turn it
off for good:

```toml
[editor]
reload_auto = false
```

## The recovery copy

While a file has unsaved changes, yumete writes a copy of it every few
seconds, at most five, and when you stop typing. The copy goes to the
`drafts` folder in yumete's data directory, as Neovim keeps its swap files,
so nothing is added to the folder you write in. It is named for the file's
whole path with each `/` written `%`: the copy of `/home/me/book/chapter.md`
is `%home%me%book%chapter.md.<number>.yumete-swp`, the number being the
running yumete's, so two yumetes, or two windows on the same file, never
write over or delete each other's copy. Saving or quitting normally deletes
it. On macOS and Linux, closing the terminal window (`SIGHUP`) or a `SIGTERM`
makes yumete write the copy of every unsaved file on the way out.

A save writes the new text to a temporary file beside the original, ending in
`.yumete-tmp`, and then puts it in place, so a crash halfway through cannot
leave you half a file. A file saved in place — one in a folder where you may
not create files, or one with a second hard link — is written over instead.
Its old text is first copied, for you alone to read, into the `drafts` folder
(beside the file, for one with a second link), and the copy is removed when
the save is done. If the save fails halfway the old text is put back; if that
fails too, a window names the copy with its whole path, which is then the one
complete version of the old text. A file that cannot be opened for writing is
not touched and no copy is made. To keep the temporary file, and any copies
older versions left beside your files, out of git:

```gitignore
*.yumete-tmp
*.yumete-swp
```

Do not write `*.yumete`: it also matches the project's `.yumete/` folder,
where its settings and wiki live. Copies that older versions wrote beside the
file, named `.chapter.md.<number>.yumete-swp` or `.chapter.md.yumete.<number>`,
are still found and offered; `.*.yumete.*` ignores the second kind.

If yumete, the terminal or the machine stops before you saved, the next time
you open the file it asks:

```
unsaved draft found

'chapter.md' has a draft from 10-29 23:56, left when the last session ended
without saving; the file itself was saved at 10-29 23:55.

y  recover
d  throw the draft away
n  leave it for now
```

The draft is never loaded without asking, and `y` asks once more (`y`
recover it, `d` compare, `n` cancel), so no single key replaces your text.
After recovering, `u` goes back to the version on disk, and `:w` keeps the
draft. After `n` the file shows `[draft]` after its name in the status line,
and `:recover` asks again whenever you like. Typing does not overwrite a draft
nobody has claimed, and `:q!` does not delete it; only `d` does.

### Unnamed buffers

A buffer with no file name, such as the one `ye` opens with no arguments,
keeps its copy in the same `drafts` folder, under a `scratch-` name, once
something has been typed in it. After a crash the next start says:

```
1 unsaved draft(s) — :recover opens them
```

`:recover` opens each one as a buffer. Save it with `:w <name>` to keep it.

To turn recovery copies off altogether:

```toml
[editor]
autosave = false
```

## Local history

Every save keeps a copy of what it wrote. A save that changes nothing keeps
nothing, and saves less than ten minutes apart count as one: the later one
replaces the earlier.

In a book, a folder with `.yumete/` in it, the copies are kept in
`.yumete/history/`, so they travel with the manuscript; a `.gitignore` there
keeps them out of git. A file outside any book keeps them in yumete's data
directory, under `history/`. Renaming a chapter outside yumete keeps its
history: the first save under the new name finds it.

Old copies are thinned as you go: everything from today, one an hour for the
last seven days, one a day for the last sixty days. Older ones are removed. A
copy you have named is kept for good.

`:history` lists this file's earlier versions in one picker, in three blocks
with a rule between them, each newest first:

| Block | A row is | It shows |
| --- | --- | --- |
| unsaved | a change you have made since the last save (or since opening the file), one row a minute | the time, how many characters it added or removed, whether it is the current state, the text on disk or unsaved, and the first line it changed |
| saved | a copy a save kept | its time, how many characters it added or removed, and its name |
| commits | a git commit that changed the file | its time, its short hash, and the first line of its message |

A time is written `11-16 09:30`; a row from another year shows its date with
the year instead, `2025-11-16`. The rows are what you search: the first
letters of a hash find that commit, `11-1` narrows by date, and a word finds a
commit by its message. The rules are drawn while nothing is typed.

The unsaved rows are kept in memory only and are gone when yumete closes. The
commits come from git, so a file in a repository has them even with
`--private` or `history = false`, and before it was ever saved from yumete.
Renames are not followed: the commits are those of the file under the name it
has now.

The same list is read three ways. In each, the preview beside the list is a
small version of what `Enter` opens, and the list's name says which reading it
is: `history of a.md`, `history of a.md: against now`, `history of a.md: each
change`. Each command takes a path, for another file's history:
`:history-changes notes/ch03.md` opens that file and lists its history. A file
with no history to list, and a path that is not a file, are said and nothing
is opened.

| Command | Key | Preview | `Enter` on a saved copy or a commit |
| --- | --- | --- | --- |
| `:history` |  | the text of that version | opens it alone, read-only, in the other window, to read or yank from |
| `:history-diff` | `Space V` | how it differs from what you have now, word by word | opens the [two-column view](#diff-in-two-columns) of that version beside the buffer you are writing |
| `:history-changes` | `Space v` | what that version changed: how it differs from the version before it | opens the two-column view of the version before it beside it, both read-only |

The preview and the two columns are headed by the two times compared, such as
`11-16 09:30 → now` or `11-15 21:10 → 11-16 09:30`; above a commit's preview
stand its short hash, its author and its whole message.

The version before a saved copy is the save before it. The version before a
commit is the commit git names as its parent among those that changed this
file, which in a history with branches is not always the row below it. The
first version of all has nothing before it: `:history-changes` shows its text
and says so, and `Enter` opens it alone. So does a version whose version
before holds no text, such as the commit that brought a deleted file back.
A commit that does not hold the file (it was deleted there), or holds
something that is not text, stays on the list; its preview says which, and
there is nothing for `Enter` to open or `A-r` to put back.

| Key | Action |
| --- | --- |
| `Enter` | on a saved copy or a commit: open it as the table above says; on an unsaved change: go back (or forward) to it through undo, so undo and redo still reach the rest |
| `A-p` | the next reading of the same list: the version, against now, its own change. What you typed and the highlighted row stay |
| `A-r` | put that whole text back into the buffer as one edit; `u` takes it back. The buffer is left unsaved, and a commit's text comes back with this file's own line endings |

Nothing in this list checks a commit out or touches the files on disk. It
opens on the version you opened or put back last for this file, whichever of
the three commands you use. A list is of one file: brought back with
`Space '` in another file, it still shows the first file's rows, every row
says so, and nothing is opened or put back.

`:history-label <name>` names the newest copy, for example
`:history-label sent to the editor`; with unsaved changes, the name goes to
the last save. `--private` and `[editor] remember = false` keep no history.
To turn it off by itself:

```toml
[editor]
history = false
```

## Seeing what changed

### The change bar

The column between the line numbers and the text marks lines that differ from
the last commit (`HEAD`), or, in a file git does not track, from the saved
copy. It follows the buffer, unsaved changes included, a moment after you
stop typing. It is on by default; `:view-diff off` hides it, and `[editor] diff_gutter = false`
turns it off for good.

| Mark | Meaning |
| --- | --- |
| green | a new line |
| blue | a changed line |
| a thin line at the top of a line | lines were deleted just above it |

| Key | Action |
| --- | --- |
| `]g` `[g` | next / previous change |
| `Space x` | show what this block was before, in a float |
| `Space X` | the same, in the Info sidebar; there `u` puts the old text back |
| `mi g` | select the changed lines around the cursor |

Resting the mouse on a bar shows the same old text as `Space x`.

### Who last changed a line

`:view-blame` turns on inline blame: after the line the cursor is on, a dim
note names who last committed it, how long ago, and the commit's summary:

```
她伸手去碰，指尖一涼。  Lin Qiu, 3 days ago • Plant the orchard
```

A line typed into or added since the last commit has no note; the change bar
already marks it. Resting the mouse on a note shows the commit's hash, the
author's name and address, and the date. Git is asked when you turn the note
on and when you open, reload or save the file, never while you type; between
those times the notes follow your edits. On a wrapped line the note goes after
the last row when there is room, and is shortened or left out when there is
not. It is not drawn in Insert mode, on vertical pages, or on a line that
already shows a diagnostic. In a file git does not track, the switch says so
and stays off. It is off by default; `:view-blame` again, or `:view-blame off`, hides it.

### `:diff`, in two columns

`:diff` opens the file as saved beside the buffer you are writing.
`:diff <path>` puts another file beside it, such as an earlier draft; a
relative path counts from this file's folder. `:git-diff` compares against
git: `HEAD` by default, or the commit you name (`:git-diff HEAD~3`,
`:git-diff v1.0`). Both compare the buffer, unsaved changes included.

The two columns scroll together, the old text on the left and the buffer on
the right, each under a heading that names it. Matching lines stand side by
side, with empty rows where one side has lines the other lacks; a rewritten
paragraph has its changed words marked; two texts with little in common are shown side by side
without marks. The [scrollbar](/writing/page#soft-wrap-view-wrap) marks where
the differences fall.

| Key | Action |
| --- | --- |
| `C-w h` `C-w l` | move to the other column; the old text can be read, searched and yanked from, and is read-only when it is a saved file or a commit |
| `]g` `[g` | next / previous change |
| `:diff-get` | take this change from the other column into this one; a read-only column takes nothing |
| `:diff-put` | give this change to the other column; refused into a read-only one |
| `:diff-fold` | fold each long unchanged run to one row; again shows them |
| `:diff-swap` | swap the two columns |
| `:diff` or `:git-diff` with no argument | close the view |

`:diff-get` is how one paragraph comes back from an older version: open the
version with `:history-diff` and `Enter`, go to the change, and take it.

A column that shows a saved file, a commit or an earlier version is a copy
made for the view, with no tab, shown nowhere else. A command about the file,
typed there, runs on the file the copy is a version of:

- `:history`, `:history-diff` and `:history-changes` list that file's history,
  and a list kept open with `A-Enter` goes on working over the view;
- `:vsplit`, `:hsplit`, `:diff <path>`, `:git-diff <commit>` and `:git-show`
  close the view first and then act on the file;
- `:buffer-close` closes the view, and `:buffer-close-others` keeps the file
  and closes the others.

Closing the file a view is of closes the view with it.

### `:diff-report`, word by word

`:diff-report` compares **words**, not lines, with the word boundaries of `w`,
so one changed word in a long Chinese paragraph is reported as that word.
With no argument it compares the buffer with the saved file,
`:diff-report <path>` with another file, and `:git-diff-report` with git
(`HEAD`, or the commit you name). The report is a read-only buffer, one pair
of rows per change:

```
3-  她伸手去碰，指尖一涼。
3+  她伸手去碰了碰，指尖一涼，那朵花就化了。
```

The `-` row is the old text, the `+` row the new; removed words are drawn on
red, added words on green. Each row carries its line number in its own file,
and `gf` on either row goes to that place in the file you are editing.

### Every file changed since a commit

`Space g` lists the files git reports as changed, plus the buffers with
unsaved changes. `:git-changed` with a commit — `:git-changed v0.27.0`,
`:git-changed HEAD~3`, `:git-changed main@{yesterday}`, anything git reads as
one revision — lists every file changed since then, committed, not yet
committed, or not yet tracked:

| Letter | Meaning |
| --- | --- |
| M | modified |
| A | added |
| D | deleted |
| R | renamed |
| U | not tracked by git |

Choosing a file opens it beside its version at that commit, as
`:git-diff <commit>` does; `Space '` brings the list back where you left it.
A renamed file is compared with the text under its old name, and a deleted
file opens empty beside what it used to hold. The list's title names the
commit and when it was written, and whether it counts from a branch's split
point or its tip.

A branch keeps moving after you leave it, so `:git-changed main` also lists
what was done on main since. `:git-changed main...` (git's own spelling)
counts from the commit where this branch left main: only your branch's
changes, each file beside its text at that commit. A range such as `a..b` is
not accepted. When nothing has changed it says so; when git cannot read the
commit, git's own message is shown.

`:git-changed` alone lists this branch's commits, newest first, the whole
history. Each row reads as a commit in `:history` does — time, short hash,
first line of the message — with the branch and tag names on that commit in
brackets, `[main, v0.27.0]`, as `git log --decorate` writes them. A local
branch, tag or remote branch (`origin/main`) whose tip is in this branch's
history is named on its tip; one that went its own way is named on the commit
where it split off, as `feature (split point)`. A branch that shares no
history with this one is not named, nor is the branch you are on: its tip is
the first row. A branch or tag name typed whole puts its commit first, before
commits whose message merely holds the word. The preview shows the commit, its
short hash, author and whole message, above the files `Enter` would list, each with its letter.

| Key | In the list of commits |
| --- | --- |
| `Enter` | the files changed since this commit; on a split point, since the split (`:git-changed feature...`) |
| `A-t` | on a split point: the files changed since that branch's tip (`:git-changed feature`) |
| `Enter` on no row | the query is the revision: `HEAD~3`, `main@{yesterday}`, `main...` |

In the list of files, `C-o` goes back to the commits, on the commit it counted
from. `Space B` opens the files changed since the commit you compared last, on
the file you opened from it last; before you have compared one, the list of
commits. None of this checks anything out or changes git.

### `:git-show`

`:git-show` opens the committed copy of this file (`HEAD`, or the commit you
name) read-only in the other window, at the line you are on, while the keys
stay in the file you are writing. Asking again replaces that copy. When git
has no answer, such as for a file never committed, git's own message is shown.

### What git may run in a repository

A repository's own settings (`.git/config`) can name programs for git to run,
and yumete asks git about a repository as soon as you open a file in it, so it
asks in a way that runs none of them: no file-system monitor, no hook (neither
a file in the hooks folder nor one named in the configuration), no pager, no
external diff or text conversion, no check of a commit's signature, and
nothing fetched. A file's committed text is read as that file alone: a
submodule standing where the file was is no text. A submodule is compared by
the commit it stands on and never looked into, so one with uncommitted
changes of its own is not listed as changed; one on another commit is.

**Filters** are the one kind that waits for your word. A filter is a program
git runs on a file whenever it compares the file with what is stored:
git-crypt and `git lfs install --local` each write one into the repository's
settings. The first time you open a file in a repository that defines a
filter of its own, yumete asks the [question it asks about a project's own
language server](./languages.md#where-yumete-looks-for-the-program), naming
the command git would run:

| Key | Effect |
| --- | --- |
| `y` | trust the folder; git runs its filters from now on |
| `n` | not this time; the next session asks again |
| `x` | never run them, and never ask again |

Until the answer is yes, git leaves those filters out and compares the stored
form with the file as it lies: an encrypted file or one kept by LFS is listed
as changed by `Space g` and `:git-changed`, and `:view-blame` has no notes for
its lines. It is the same answer as for the folder's own programs, kept in the
same place, and `:workspace-trust`, `:workspace-exclude` and
`:workspace-untrust` say or forget it without the question. The folder is the
one whose `.git` holds the settings, which for a submodule or a second work
tree is the main repository's. A work tree whose `.git` points at a git folder
of its own that the main repository does not list among its work trees
answers for what that git folder brings itself, whatever repository it names
as the one it shares.

A filter in your own git configuration (`~/.gitconfig`, where a plain
`git lfs install` writes it) is your own program and always runs, unless the
repository defines one of the same name. A repository that defines no filter
is never asked about.

## Sessions: `-r` and `:resume` {#sessions-r-and-resume}

yumete records which files are open, separately for each project (see
[A book of many files](../writing/book.md#the-project-and-the-working-directory)),
in the data directory, so nothing is added to the project. The session is
written whenever the open files change, not only when you quit, so `-r` also
brings them back after a crash.

```
$ ye -r
```

`-r` (`--resume`) reopens those files, each at the line you left it on, and
brings back the windows: how they were split, the file and the place in each,
which sidebars were open, and where the keys were. A window whose file has
gone is left out, and its neighbour takes its room. The session also keeps how
the page looked — the layout, the `:view-*` settings and the theme, where they
differ from your config — and `:reload-config` puts everything back the way
the config says. `:resume` reopens the files from inside the editor, adding
them to what is already open and leaving your windows as they are. At most 24 files are kept; files that have moved or
been deleted since are skipped quietly. Quitting with no file open leaves the
last session alone. See [Windows and the sidebar](./windows.md).

To resume every time you start without a file name:

```toml
[editor]
session = true
```

Then `ye --new` starts on an empty buffer.

`[editor] remember = false` keeps no memory at all: no session, no recent
files, no line to return to, no local history. `--private` does the same for
one run. Recovery copies are kept either way.

## Copying to and from other programs

The terminal keeps `Cmd+C` and `Cmd+V` for itself. Use the `Space` menu:

| Key | Action |
| --- | --- |
| `Space y` | copy every selection to the system clipboard, one to a line |
| `Space Y` | copy the main selection only |
| `Space p` `Space P` | paste from the system clipboard after / before |
| `Space R` | replace the selection with the system clipboard |

The terminal's own paste also works; the text arrives as text, not as keys.
Copying goes through the terminal, so it works over ssh and tmux. Pasting
reads the local clipboard (`pbpaste` on macOS, `wl-paste` or `xclip` on
Linux). Recent yanks and deletes are kept too; `Space "` lists them. See
[Registers](../reference/registers.md).
