# Language servers

yumete understands code in two ways. Built-in grammars give every supported language
its colours, indentation, comments and outline, with nothing to install. A **language
server** is a separate program you install yourself; when one is running, yumete shows
its errors and offers its completions, definitions, renames and fixes. The editor speaks
the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/),
the same one helix and VS Code use.

## Supported languages

Each language below has a grammar compiled into yumete. A grammar gives you:

- syntax colours, in code files and in Markdown code fences (```` ```py ````, ```` ```rust ````)
- tags in comments in the diagnostics' colours, with helix's words: `TODO`, `NOTE` and
  `PERF` blue, `HACK` and `WARN` amber, `FIXME`, `BUG` and `XXX` red, `TIP` and `HINT`
  grey, and a `(name)` before the colon. Markdown and Typst comments (`<!-- -->`,
  `%%…%%`, `//`) get them too; a `Note:` in a sentence does not.
- indentation after an opener, on `Enter` and on `o`. An indent nothing is
  typed after goes again: under vim on Enter, `Esc`, `C-o` or an arrow to
  another line; under helix on `Esc` when the line break was all the Insert
  wrote. Under helix, Enter with only blanks before the cursor breaks the line
  at its start, leaving the line above empty.
- indent guides, off unless you turn them on: `[editor] indent_guides = true` draws a
  rule at each level of a line's leading blanks, as helix's `[editor.indent-guides]`
  does, with `indent_guides_character` and `indent_guides_skip_levels` for helix's
  `character` and `skip-levels`. The rule of the block the cursor is in is drawn darker
  (`indent_guides_scope`, on). Code files only.
- comments, as in helix: `Space c` or `C-c` comments the lines (and takes off a block
  comment already round them), `Space A-c` uses line comments only, and `Space C` wraps
  exactly what is selected in a block comment, half a line included. In a fenced block
  the comment is the block's language. In Markdown, Typst and HTML, `Space C` over
  several whole lines puts `<!--` and `-->` on lines of their own (the
  `[editor] block_comment_lines` setting, on by default). Under the vim keymap `gc{motion}`, `gcc` and Visual `gc` comment
  lines, as in Neovim (the flavour's `vim_comment_keys`).
- the symbol picker (`Space s`) without a server, and `]f` `[f` to the next or previous function, `]t` `[t` to
  the next or previous class
- text objects such as `mi f` (inside a function) and `mi c` (inside a comment); see
  [match mode](../reference/match.md)

The name in the first column is the one you write in `[lsp.<name>]` and
`[language.<name>]`.

<!--@include: ../generated/en/languages.md-->

## What a server gives you

| Key | What it does |
| --- | --- |
| `gd` `gD` `gy` `gi` | go to the definition, the declaration, the type's definition, the implementation, across files: one is gone to, several open a picker. `C-o` comes back |
| `gr` | every place the name is used: one is gone to, several open a picker showing the line around each |
| `Space k` / `Space K` | documentation for the name under the cursor, in a float / in the sidebar. The code in it (the signature, examples) is coloured as on the page, by the language its block names, or by this file's language when it names none |
| `Space s` / `Space S` | the symbols of this file / of the project, in a picker; the project one asks the server again as you type |
| `Space d` / `Space D` | the diagnostics of this file / of the project, in a picker |
| `Space l` / `Space L` | the diagnostics on this line, in a float / in the sidebar |
| `]d` / `[d` | the next / previous diagnostic; `]D` / `[D` the last / first |
| `]q` / `[q` | the next / previous row of the last listing (`:diagnostics-all`, a `:check-…`, `:git-diff`), from any file; `]Q` / `[Q` the last / first |
| `Space r` | rename the name everywhere: opens `:lsp-rename` with the old name typed in. Edit it and press `Enter` |
| `Space a` | code actions for the selection: quick fixes, refactors. Pick one from the list |
| `C-n` `C-p` or `C-x` (Insert) | open the completion list by hand: `C-n` writes the first item in and `C-p` the last, as in vim; `C-x` only opens it |
| `C-s` (Insert) | ask for the signature by hand, as in Neovim; while it is up, the next overload. With the flavour's Windows keys on, `C-s` saves instead |
| `Alt-n` / `Alt-p` (Insert) | the next / previous overload of the signature, round from the last to the first, as in helix |
| `:diagnostics-all` | every diagnostic from every file, as a `path:line:` listing; `gf` on a line goes there |

In Insert mode, completion opens by itself as you type a word or after `.` and `:`.
`Tab`, `C-n` or `Down` write the next item into the text, `Shift-Tab`, `C-p` or `Up` the one before; typing on keeps it, `Enter` keeps it and starts a new line as it always does (helix's `Enter` accepts instead), `C-y` keeps it and closes the list without a new line, `C-c` (or `C-e`) takes it back out, and `Esc` keeps it and leaves Insert mode in one press, as in helix. The right column shows each item's kind (function, struct…), and deprecated items are crossed out.
Each letter you type narrows the list at once without asking the server again. When
you type `(` or `,` inside a call, the signature appears beside the cursor,
coloured as on the page, with the parameter you are filling in on the selection's
ground. Under it are that parameter's documentation and the first paragraph of the
function's; `Space k` has the rest, and `[editor] signature_help_docs = false`
leaves the signature alone. A function with several overloads shows one, with
`2/10` on the float's border.

While a float with more than it shows is open, `PageUp`, `PageDown`, `C-u` and `C-d`
scroll it instead of the page, and the command line says so; the float's border
keeps only its count. A float that shows all of it leaves them to the page.

Diagnostics wait until you leave Insert mode, since a half-typed line is always broken.
In code files they show in a two-cell column in the gutter: a solid red cell for an
error, and a pale cell marked `!` for a warning, `i` for information or `·` for a hint.
The column is drawn in code files, and in a text file a server checks, only while
line numbers are on.

With end-of-line diagnostics on, the loudest message of a line is also written
after it: two cells after the text, in the colour of its column,
cut with `…` at the window's edge, and never in the way of the cursor. In
Markdown a line is a paragraph, so the message follows the paragraph's last
row, as in helix and nvim. It is
left off the line you are typing on in Insert mode, and it moves with its line
as you add and remove lines, until the server speaks again.
`:view-diagnostics basic` (errors and warnings), `full` (every level) or `off`
sets them for this session, and the bare command says which is on;
`[editor] end_of_line_diagnostics` sets them for good. They are off by default,
as in helix 25.07 and Zed: a grammar checker has something to say on nearly every line
of prose. helix's words are read too, in the setting and in `:view-diagnostics`: `disable` is off, `error` and `warning` are
basic, `info` and `hint` are full. Why they are off: see
[Why it works this way](/reference/why#end-of-line-diagnostics-are-off).

Rename and code actions can change files you have not opened. Those files are opened,
each gets one undo step, and nothing is saved until you save it.

`gd` in a text file follows footnotes and links instead; see [the page](../writing/page.md).

## Configuring a server

Servers are set in `config.toml`, one table per language:

```toml
[lsp.rust]
command = "rust-analyzer"

[lsp.typescript]
command = "typescript-language-server"
args = ["--stdio"]
```

`command` is the program and `args` its arguments, as a list. The program is started
directly, not through a shell. Writing a language replaces its whole factory entry, and
`command = ""` turns the language's server off.

`config` is any table, as in helix's `[language-server]` tables. It is sent to the server
as its initialization options, sent again once the server is ready, and used to answer
the settings the server asks for:

```toml
[lsp.json]
command = "vscode-json-language-server"
args = ["--stdio"]
config = { provideFormatter = true, json = { validate = { enable = true } } }
```

The factory entries for the CSS, HTML and JSON servers carry helix's `config` already
(formatting on). Since writing a language replaces its list, an entry you write has only
the `config` written on it.

A language can list several servers, as an array of tables:

```toml
[[lsp.python]]
command = "ty"
args = ["server"]

[[lsp.python]]
command = "pylsp"
```

Every server in the list that is installed is started. Diagnostics come from all of them,
and `Space a` gathers code actions from all of them. Other questions (documentation,
definitions, references, completion, renames) go to the first one in the list that is
running, so put the one that answers those best first.

Every language in the table at the top of this page comes with helix's servers filled
in, so installing one is enough. Three lists differ from helix's: Python's puts
`ruff server` last, because it answers no documentation requests, Mojo starts
`mojo-lsp-server` directly rather than through `pixi run`, and Go has only `gopls`,
because `golangci-lint-langserver` needs settings yumete cannot pass to it. A language you write replaces
its list. `tsx` is its own name, separate from `typescript`, so changing the TypeScript
server for TSX files too needs `[lsp.tsx]` as well.

### A server for every language

A spelling or grammar checker such as `harper-ls` or `typos-lsp` reads the comments
of any language and plain prose. Write it once under `[lsp."*"]` (the quotes are
TOML's) and it starts beside each language's own servers:

```toml
[lsp."*"]
command = "harper-ls"
args = ["--stdio"]
except = ["toml", "text"]
```

`except` lists the languages it stays out of, and `text` is a file with no language,
such as `notes.txt`. A language's own `command = ""` turns off only that language's
servers, so `except` is how you keep the checker out of a language while keeping its
own server. `[lsp."*"]` can be an array of tables like any other entry, each with its own
`except`. It comes after each language's own servers, so questions sent only to the
first server (documentation, definitions) still go to the language's own. A program
already in a language's list starts once. Nothing is filled in: a checker you have
installed for another editor is not started until you write this.

### Where yumete looks for the program

yumete looks for a server inside the project before `PATH`, because package managers
install tools there: a Python or Mojo server in the project's own environment, a
TypeScript server or ESLint in `node_modules`. Starting from the file's folder and going up to the outermost git repository, it checks `.venv/bin`, `venv/bin`,
`node_modules/.bin`, and the environments under `.pixi/envs/` and `.direnv/`. Outside a
repository only the file's own folder is checked. Of several
pixi environments, the one you started yumete in (from `pixi shell`) comes first, then
`default`, which is the one `pixi run` uses, then the rest by name. A copy
found there wins over one on `PATH`, because it matches the project's own interpreter
and dependencies, and the status line says so when it is used. A `command` with a `/`
in it is taken as a path.

A copy found in the project is used only once you have trusted the folder that holds
it (the one with `.venv` or `.pixi` in it), because a cloned folder can put any program
there under your server's name. A copy your `PATH` already finds, as in an activated
environment, is yours and is used without asking. The first time a file would start
any other, yumete asks:

| Key | Effect |
| --- | --- |
| `y` | trust the folder; its programs are used from now on |
| `n` | not this time: the copy on `PATH` is used, or none; the next session asks again |
| `x` | never use the folder's programs, and never ask again |

`Esc` is `n`. The question says where the program is, and says so when git shows the
file came with the repository. It is asked only when a server is about to start, or a
[`:format` or `:run` command](#formatting-and-other-commands) is about to run a program the project
carries, so writing a commit message or prose never asks. The answers are kept in yumete's data
folder, not in the project, as `workspace-trust.txt`; a folder moved elsewhere is asked
about again. `:workspace-trust`, `:workspace-exclude` and `:workspace-untrust` (helix's
names) say the same for the current file's project folder without waiting for the
question, or forget what was said.

The same answer covers the filters a repository's own settings have git run (git-crypt,
`git lfs install --local`): they wait for it too, and a repository that defines one is
asked about when you open a file in it. See
[What git may run in a repository](./files.md#what-git-may-run-in-a-repository).

A server starts when you first open a saved file of its language. If none of the
configured programs can be found, the status line says so once. `:diagnostics-all`
names each running server and where its program is.

The cell right of the mode word says how the file's server is doing. While a server
starts or works, a spinner turns there. Once it is ready, the cell carries the file's
loudest diagnostic in the gutter's own marks: a red cell for errors, `!` for warnings,
`i` for information or hints. It is blank when there is nothing to say, and in prose
files that have no server. A dim `?` means a server is configured for this language
(Typst counts, for its preview) but is not running: not installed, failed to start, or
exited. `:info` says which, which commands it looked for, and counts the errors,
warnings and information.

`:lsp-info` lists every server started this session: its program, the name and
version it reports, and how many files it has been told about, then each language
whose server is not running and why. `:lsp-restart` restarts the current file's
servers, and `:lsp-stop` stops them until `:lsp-restart`. A server that will not
start, exits or never answers is written in the log with the last lines it
printed; `:log-open` shows the log. Before opening anything, `ye --health` (or
`ye --health rust`) says which servers are found on your PATH.

`[lsp.<name>]` is read from the global file only: a project's own
`.yumete/config.toml` that sets it is ignored for that part, and says so at startup
(see [What a project file cannot set](./configuration.md#what-a-project-file-cannot-set)).

## Servers for text files

Markdown and Typst come with helix's servers filled in, and each starts when it is
installed: `marksman` (links and headings), `markdown-oxide` (notes linked with
`[[ ]]`) and `rumdl` (markdownlint's rules) for Markdown, `tinymist` for Typst. With
none of them installed a text file opens without a word about servers. `rumdl` warns
about lines over 80 characters by default, and a Markdown paragraph is one line; a
`.rumdl.toml` with `[global]` and `disable = ["MD013"]` turns that rule off. Plain
text has no server. Writing a
language replaces its list, for example with a spelling and grammar checker such as
`harper-ls`:

```toml
[[lsp.markdown]]
command = "harper-ls"
args = ["--stdio"]

[[lsp.text]]
command = "harper-ls"
args = ["--stdio"]
```

The text-file names are `markdown`, `typst` and `text`. The server's complaints are under
`Space d`, `Space l` and `]d`, and its fixes under `Space a`.

A Typst file is writing with code in it, and the cursor decides which one it is on. On
code (a `#` expression, maths, a `@reference` or `<label>`, or the body of a code block)
the server answers as it does in a program: `Space k` shows its documentation, `gd` goes
where it says, completion offers its names (as soon as you type `#` or `@`) and `(`
shows the function's parameters. On writing, `Space k` shows the wiki entry and
completion offers words, as in any manuscript. With no server running, `Space k` on
code says so.

## Formatting and other commands

`gS` (or `:split-join`) puts the items in the brackets around the cursor on lines of
their own, one indent in from the opening line, and joins them back onto one line when
pressed again, as mini.splitjoin's `gS`. Commas inside nested brackets and strings stay
where they are, and no comma is added. `gS` is a flavour key; with the flavour `off`
only the command is left.

`:align` lines up the selected lines on a sign, `=` when you give none, as mini.align's
`=` does: the parts before it are padded to one width, with one space on either side
of the sign, or none round a full-width sign such as `：`, which is padded with
full-width spaces, and a run such as `+=` or `=>` counts as one sign. `:align :` lines them up
on a colon. Under helix's keys `s=` followed by `&` does the same with keys.

`=` asks the language server to format the selection, as helix's does; one
selection at a time, and only a server that formats a range answers.

`:format` (or `:fmt`) does not ask the language server. It runs the command the config
names for the file's language, under `[language.<name>]`:

```toml
[language.markdown]
format = { run = "rumdl check --fix {file}" }

[language.typst]
preview = { run = "tinymist preview --no-open {file}", kind = "server" }
```

`format` is used by `:format`, `preview` by the browser preview (`:preview-browser`, or
`:preview` where the page cannot be drawn beside the text), and any other name you give
by `:run <name>`. `{file}`, `{dir}` and `{name}` are replaced with the file's path, its
folder and its name. `kind` says how the command runs:

| `kind` | Effect |
| --- | --- |
| `once` (default) | run it, then read the file again |
| `server` | keep it running; `:preview off` stops it |
| `filter` | send the text on standard input and replace it with the output; `u` undoes it |

As with servers, the command is not passed to a shell, and `[language.<name>]` is read
from the global file only. Its program is looked for [as a server's is](#where-yumete-looks-for-the-program):
in the project first, a copy the project carries only once you have trusted its
folder, and a pixi one in its environment. A `:format` that would run an untrusted
folder's copy asks the question instead and leaves the text as it was; answer it and
run `:format` again.

Mojo comes with a formatter filled in, helix's:

```toml
[language.mojo]
format = { run = "mojo format -q -", kind = "filter" }
```

so `:format` works on a `.mojo` file as soon as Mojo is installed, whether pixi put
`mojo` in `.pixi/envs/…` or uv or pip put it in `.venv/bin`. Writing a verb replaces
that verb only, and `run = ""` takes it away.
