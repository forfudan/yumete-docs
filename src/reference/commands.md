# Commands

Press `:` to open the command line. Every command is listed below it, and the list
narrows as you type. `Enter` runs the line, `Esc` closes it.

## Typing a command

**A space shows what comes next.** After `:view-wrap ` the line lists the words the
command takes (`on`, `off`, `0`, or a number); `Tab` cycles through them, completing
the word you are typing rather than the whole line.

**A prefix nobody else has is enough**, for commands and for their arguments alike.
`:y` is `:yume`, and `:yume-scheme l` is `:yume-scheme lingming`. When a prefix fits two
names, neither is chosen: `:re` begins `recover`, `redo` and `render`, so it is
refused instead of guessed. The shortest spelling of each command is shown in brackets
in the list.

**Declared short names win over the prefix rule**: `:w` is `write` and `:e` is `open`,
even though other commands begin with those letters.

**A hyphen makes a family.** `:buffer-close` is a kind of `:buffer`, `:view-wrap` a kind
of `:view`; the list folds each family under its head (`:view- +17`) and opens it as you
type. Only some commands have a short form, and where there is one it is usually the
initials: `:bc`, `:qa`, `:wa`. A space where
a hyphen belongs is refused with the right spelling, so `:write all` is not read as a
file called `all`.

**A `!` forces.** `:q!` quits without saving, `:export! html` overwrites an existing
file. Only the commands that have something to force take it.

**The line can be edited**: `←` `→`, `Home` `End`, `C-w` deletes a word, `C-u` the
whole line, and `↑` `↓` walk this session's history. `:` and `/` keep separate histories.

## `::` — find a command by what it does

Press `:` on an empty command line (so the line starts `::`) and type what you want to
do instead of a name: `::wrap`, `::sort`, `::vertical`. Commands and keys are on one
list, ranked by how well your words fit their descriptions and a few extra search words
each one carries. Chinese works too (`::竖排`), with the input method on for that line.
`Tab` and `Shift-Tab` step through the list; `Enter` runs the command or presses the
key.

## Running a shell command

`!` in Normal mode opens the command line at `:!`, under either keymap: type the
command and `Enter` hands it the terminal. It is the flavour's `shell_on_bang`; with it
off, helix's `!` inserts the command's output before the selection, as in helix.
Under the vim keymap `!` in Visual mode opens the command line at `:pipe` instead,
to put the selected lines through a command, as vim's does.

| Command | What happens |
| --- | --- |
| `:run-shell-in-buffer <command>` (`:sh`) | runs it and opens the output in a buffer you can search and copy from |
| `:!<command>` | hands the terminal to the command so you can watch it run, then asks for a key to come back |
| `:pipe <command>` | sends the selection through the command and replaces it with the output |
| `:pipe-before` / `:pipe-after` | puts the command's output before or after the selection (helix's `:insert-output` and `:append-output` are the same commands) |
| `:pipe-to <command>` | sends the selection to the command and keeps nothing back |
| `:run-in-terminal <command>` | gives a program the whole terminal and comes back the moment it ends, with no key to press |

The command goes through `$SHELL -c`, so pipes and globs work. A command that
fails leaves the text as it was, and what it complained of is on the status line. On a shell line the
prompt reads `Shell:`, and `Tab` completes program names (the first word) and file names
(the rest). The newest earlier shell command that begins with what you have typed waits
in grey after the cursor; with nothing typed that is the last one. `→`, `End` or `C-e`
at the end of the line takes all of it, and `A-f` one word. `Tab` never takes it, so
the list and the grey guess can both be on the line. `Enter` runs what is typed and no
more.

## lazygit and yazi

Two programs get the terminal and give it back when you leave them, if they are
installed (`brew install lazygit yazi`, or `scoop install lazygit yazi`):

| Command | What happens |
| --- | --- |
| `:git-lazygit` (`:lazygit`, `:lg`) | [lazygit](https://github.com/jesseduffield/lazygit) in the current file's repository: look at the changes, stage, commit; `q` comes back |
| `:files-yazi` (`:yazi`) | [yazi](https://github.com/sxyazi/yazi) opened on the current file; `Enter` on a file (or on several selected) opens them here, `q` comes back with nothing opened. A chosen picture (png, jpg, gif, webp, svg, avif, bmp, tiff) is not opened but put in at the cursor as a reference relative to the current file: `![](pic.png)` in Markdown, `#image("pic.png")` in Typst, the path alone elsewhere; several go in one a line, as one undo step |

lazygit sees what is on disk, so with unsaved changes `:git-lazygit` asks you to save
first (`:wa`); `:git-lazygit!` opens it anyway. When either comes back, files that
changed on disk (after a checkout or a stash, say) are read again, unless you have
unsaved changes in them, in which case the status line says so.

## Arbitrary-precision numbers

With [decimo](https://github.com/forfudan/decimo) installed
(`brew install forfudan/tap/decimo`), two commands put an exact value into the text:

| Command | What happens |
| --- | --- |
| `:decimo pi -P 50` | evaluates the expression to 50 significant digits and puts the result at the cursor, on the same line |
| `:decimo-replace -P 50` | evaluates the selected text, `sqrt(2)` for example, and replaces it with the result |
| `:decimo-append -P 50` | evaluates the selected text and keeps it, writing ` = ` and the result after it: `sqrt(2) = 1.414…` |

After `:decimo` the expression is written as it is, parentheses and all; the other
two take the selection, and only options after them. `-P` (or `--precision`),
`-R`, `-S`, `-E`, `--pad` and `--delimiter` are decimo's own options. When decimo
cannot evaluate it, the text is left alone and the status line says why.

## Every command

This table is written from the editor's own command list (`ye --docgen`), so it always
matches the version it was generated from.

<!--@include: ../generated/en/commands.md-->
