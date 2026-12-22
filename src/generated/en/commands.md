<!-- Written by `ye --docgen`. Do not edit: change the editor and regenerate. -->

| Command | Arguments | What it does |
| --- | --- | --- |
| `:cd` `:change-current-directory` | `<path>` | change the working directory |
| `:pwd` `:show-directory` |  | show the working directory |
| `:vsplit` `:vs` | `<path>` | split a window beside (as C-w v), optionally opening a file |
| `:hsplit` `:hs` `:split` | `<path>` | split a window below (as C-w s), optionally opening a file |
| `:vsplit-new` `:vnew` `:vne` |  | open a blank window beside (as C-w n v) |
| `:hsplit-new` `:hnew` |  | open a blank window below (as C-w n s) |
| `:open` `:o` `:e` `:ed` `:edi` `:edit` | `<path>` | open a file |
| `:new` `:enew` `:ene` |  | new empty buffer |
| `:write` `:w` | `<path>` | save; with a path, save a copy (`:write-as` switches to it) |
| `:write-all` `:wa` |  | save every file that changed |
| `:write-as` | `<path>` | save under a new name and switch to it (`:w <path>` only writes a copy) |
| `:file-rename` `:mv` | `<path>` | rename or move this file and go on editing it (a relative name is read from its folder) |
| `:file-trash` | `<path>` | move this file, or the path given, to the trash; never a permanent delete |
| `:file-new` | `<path>` | make an empty file, or a folder for a name ending in / (read from the working directory) |
| `:write-buffer-close` `:wbc` | `<path>` | save this file, then close it |
| `:recover` |  | ask whether to restore unsaved changes |
| `:history` | `<path>` | this file's earlier versions: unsaved states, saved copies and commits |
| `:history-diff` | `<path>` | this file's earlier versions, each against what is written now |
| `:history-changes` | `<path>` | this file's earlier versions, each by what it changed |
| `:history-label` | `<name>` | name this file's newest version |
| `:encoding` | `utf-8｜gb18030｜big5｜shift-jis｜euc-jp｜euc-kr｜utf-16le｜utf-16be` | the encoding the file is saved in: utf-8, gb18030, big5, shift-jis, euc-jp, euc-kr, utf-16le or utf-16be |
| `:reload` `:rl` |  | reload the file; ! discards your changes |
| `:reload-all` `:rla` |  | reload every open file; files with unsaved changes are left alone, ! discards them too |
| `:reload-config` `:config-reload` |  | reload config.toml without restarting |
| `:config-open` |  | open the global config.toml |
| `:log-open` |  | open yumete's log, where crashes, hangs and failures are written |
| `:config-open-workspace` |  | open this project's .yumete/config.toml |
| `:reload-auto` | `on｜off` | reload when the file changes on disk; only warn if you have unsaved changes |
| `:readonly` `:ro` | `on｜off` | read-only: lock this file against editing |
| `:goto` | `<line number>` | go to a line (`:42` also works) |
| `:count` `:wc` |  | word count; `:count-progress` for today, `:count-target` for a daily goal |
| `:count-progress` |  | today's word count, and how far to the target |
| `:count-target` | `<number of characters>｜off` | daily word target; `:count-target off` turns it off |
| `:check-usage` |  | check usage: where a word is spelled two ways, list the less common spelling |
| `:check-config` |  | check the config: the line that breaks the whole file, and unused keys |
| `:check-names` | `file｜book` | check names: names from the wiki and words.txt written with a homophone, or in another script, variant or compatibility form; book checks every file |
| `:check-spelling` | `file｜book` | check English spelling: list the words the built-in English dictionary does not know, leaving out code, addresses and acronyms; book checks every file |
| `:check-typo` | `file｜book` | check homophone slips: list two to four characters no word list has that one homophone turns into a common word; 的地得 and 在再 are left alone; book checks every file |
| `:diagnostics-all` |  | list every problem the language servers report; gf jumps to each |
| `:check-charset` |  | check the character set: characters in no standard list, which most fonts lack |
| `:check-merge` |  | list the merge conflicts in this file |
| `:check-punct` |  | check punctuation: half-width marks in Chinese, `...` for ……, and unclosed 「」()《》 |
| `:convert` | `s｜t｜tw｜hk｜jp｜c｜g s｜t｜tw｜hk｜jp｜c｜g` | simplified/traditional conversion via opencc; :convert lists the pairs |
| `:quit` `:q` |  | close this region; in the last window, quit the editor (`quit!` discards changes) |
| `:quit-window` `:close` `:clos` `:clo` |  | close this region, but never the last window (vim's `:close`, short: `:clo`) |
| `:quit-others` `:only` `:on` |  | keep only this window; close other windows and sidebars (vim's `:only`, short: `:on`) |
| `:window-width` | `<N｜+N｜-N>` | this window's width in columns; `40` sets it, `+5` and `-5` change it, bare says it |
| `:window-height` `:resize` `:res` | `<N｜+N｜-N>` | this window's height in rows; `12` sets it, `+3` and `-3` change it, bare says it (vim's `:resize`, short: `:res`) |
| `:window-equal` |  | share every row and column of windows equally again |
| `:window-zoom` | `on｜off` | zoom this window: it takes the whole text area, the other windows are not drawn, and the layout is kept |
| `:quit-all` `:qa` |  | close all files and quit (short: :qa) |
| `:quit-error` `:cquit` `:cq` | `<0–255>` | quit with an exit status (1 if not given), so the program that opened yumete gives up — git aborts the commit; every unsaved change is discarded |
| `:write-quit` `:wq` | `<path>` | always save, then quit (short: :wq; :x saves only if changed) |
| `:write-quit-all` `:wqa` `:xa` |  | save every file that changed, then quit |
| `:exit` `:x` `:xit` | `<path>` | save if changed, then quit (short: :x, also :xit) |
| `:write-if-changed` `:update` `:up` |  | save if changed, and stay (short: :up) |
| `:undo` `:u` |  | undo the last change |
| `:earlier` `:ear` | `<steps>｜<time>` | undo a number of steps, or back in time (5m, 1h) |
| `:later` `:lat` | `<steps>｜<time>` | redo a number of steps, or forward in time |
| `:redo` `:red` |  | redo |
| `:word` `:wd` |  | word segmentation: list, mark, level |
| `:word-mark` | `off｜color｜ink｜tint｜line｜hue｜fg｜bg｜rule` | word mark |
| `:wiki` | `<entry name>` | look up an entry by name, even misspelt or out of order |
| `:wiki-edit` |  | open this project's .yumete/wiki.md, creating it if needed |
| `:wiki-global` |  | open the global wiki.md, shared by a whole series |
| `:keymap-yumete-flavor` | `off｜basic｜full` | Yumete keymap flavour: a few changes on top of helix/vim; no argument shows the current one |
| `:links` | `list｜graph｜off` | links panel: what [[links]] here and what this links to; list, graph or off |
| `:links-export` |  | export the project's link graph to .yumete/graph.html and open it in the browser |
| `:links-reindex` |  | reread the project's [[links]] |
| `:wiki-mark` | `color｜line｜off` | how wiki names are marked in the text: gold, underline, or none |
| `:wiki-where` |  | wiki sources: files read, entries in each, and what cannot be marked |
| `:wiki-reload` |  | reload the wiki and every file it includes |
| `:word-list` |  | the word list in use |
| `:word-list-local` |  | open this project's word list, .yumete/words.txt (names of people and places) |
| `:word-list-global` |  | open the global word list, segmentation.txt |
| `:word-list-reload` |  | reread both word lists, this project's and the global one |
| `:word-level` | `off｜strict｜balanced｜full` | word level: how readily characters join into words |
| `:word-discover` |  | mine this file's own words: the names no dictionary has |
| `:word-discover-working` |  | mine the working directory's own words |
| `:word-discover-project` |  | mine the project's own words |
| `:word-habit` |  | habit words: those this text uses far more than usual |
| `:vertical` | `on｜off` | vertical layout: on, off for across, alone to turn it round |
| `:vertical-keys` `:vk` | `logical｜visual｜text｜screen` | in vertical text, whether hjkl follow the text or the screen |
| `:theme` | `ink｜one-dark｜github｜monokai｜dracula｜tokyo-night｜catppuccin｜gruvbox｜bw｜morandi｜<theme name>` | colour theme (light or dark: :theme-mode) |
| `:theme-mode` | `system｜dark｜light` | dark or light (system follows the terminal) |
| `:language` `:lang` | `zht｜zhs｜en｜<language>` | interface language: `zht` 繁體 / `zhs` 简体 / `en` English |
| `:version` `:ver` |  | version, and where config, data and logs live |
| `:keymap` | `helix｜vim` | keymap preset: helix (default) or vim (x s dd ^ $ and more) |
| `:keymap-actions` |  | list every action a key can be bound to |
| `:info` |  | file info: path, size, lines and characters, language, attached language servers |
| `:character-info` `:char` |  | character info: the code point, name, UTF-8 bytes and block of the character under the cursor, and a 漢字's division (as Space n) |
| `:instant-info` | `character｜wiki｜record｜docs｜diagnostics｜change` | info: which of record / diagnostics / character / wiki / docs follows the cursor (none given: by file type) |
| `:rulers` | `<column>…｜off` | column rulers for this session, over the setting: :rulers 80 100 120; bare is 80 and 100, off clears them |
| `:theme-fill` | `on｜off` | whether code and quotations get a background (off by default) |
| `:shot` | `screen｜png｜html｜txt <path>` | screenshot: to the clipboard by default, or a file in Downloads with `png`/`html`/`txt` |
| `:yume` | `on｜off` | Yume input method: on or off |
| `:yume-where` |  | where the table and other data are looked for, in order |
| `:yume-words` |  | the words, order and pins yumete learned: look and delete |
| `:yume-which` |  | the current scheme and where its table came from |
| `:yume-scheme` `:yume-s` | `lingming｜xingchen｜qingyun｜riyue｜pinyin` | start typing: load a scheme (with no name, the configured one) |
| `:yume-annotation` | `off｜next｜multi｜double｜<mode name>` | candidate annotations: off, next, or a named mode |
| `:yume-commit` | `default｜delayed｜unique｜fluency｜auto` | commit method: default (the scheme's own), delayed (頂字), unique, fluency (whole sentence) |
| `:yume-charset` | `all｜common｜tonggui｜harmonic` | charset filter: all, common, simplified or traditional characters |
| `:yume-single-char` | `both｜primary｜strict` | single characters: words and characters, characters first, or characters only; alone, the next one |
| `:yume-charset-sort` | `original｜common｜tonggui｜harmonic` | charset sort: original, or common, simplified or traditional first |
| `:yume-lanes` | `tonggui｜tongfan｜tai｜common｜harmonic｜guji｜gang｜default` | sentence lanes: put one first, or default for the usual order |
| `:yume-panel` | `box｜bottom｜inline` | where the candidates go: box by the cursor, bottom on the last line, inline under the cursor |
| `:yume-inline-preedit` | `off｜composition｜preview` | where the composition shows: off in the candidate bar, composition or preview in the text |
| `:yume-menu-size` | `<1–9>` | candidates per page (1-9, 6 by default) |
| `:yume-autocompletion` | `on｜off` | autocompletion: offer candidates before the code is finished |
| `:yume-installed` |  | use the installed table (the opposite of builtin) |
| `:yume-builtin` |  | use this scheme's built-in table, ignoring installed ones |
| `:yume-table` | `<path>` | use your own table (a Rime .dict.yaml will do) |
| `:settings-buffer` `:setlocal` `:setl` | `<options>` | set ft, ts, sw, et and tw for this buffer only; no argument shows their values |
| `:syntax` `:syn` `:setf` `:setfiletype` `:set-language` | `markdown｜typst｜text｜python｜javascript｜json｜yaml｜toml｜html｜css｜ada｜c｜gas｜go｜java｜nasm｜pascal｜r｜rust｜<syntax>` | the markup this file uses (no argument shows the current one) |
| `:pipe` | `<command>` | pipe the selection through a shell command and replace it with the output |
| `:run-shell-in-buffer` `:sh` `:run-shell-command` | `<command>` | run a command and show its output in a buffer |
| `:!command` |  | hand the terminal to a command and watch it run |
| `:which-wrap` | `<letters>` | which keys cross a line end (vim keymap): b h l < > ~ |
| `:line-numbers` `:ln` | `absolute｜relative｜none` | line numbers: absolute, relative to the cursor, or none; no argument shows the current one |
| `:view-wrap` | `on｜off` | soft wrap, on or off; `:view-wrap-width` sets the width |
| `:view-wrap-width` | `0｜<columns>` | text width in columns; `0` follows the window |
| `:view-centre` | `on｜off` | centred page: with a text width set, the text stands in the middle of the window, equal margins either side |
| `:view-zen` | `on｜off` | zen: no status line, tab bar, sidebars or line numbers, the page centred |
| `:view-scrollbar` | `on｜off` | scrollbar: each window keeps a column at its right showing where the page is in the file |
| `:view-heading-path` | `on｜off` | heading path: each Markdown or Typst window keeps a row at its top naming the headings the cursor is under |
| `:view-scrollbar-marks` | `search｜listing｜selections｜changes｜problems on｜off` | scrollbar marks: mark the lines of search hits, listing rows, changes or errors on the scrollbar |
| `:view-wrap-height` | `0｜<characters>` | characters per vertical column; `0` follows the window |
| `:view-margin` | `never｜dense｜loose｜always` | margin: whether to leave room for readings, hanging punctuation, emphasis dots and tones |
| `:view-pages-horizontal` | `<1–4>` | pages, horizontal: columns side by side, the text flowing left to right |
| `:view-pages-vertical` | `<1–4>` | pages, vertical: divide the vertical page across — top right to top left, then bottom right to bottom left |
| `:view-sentence` | `on｜off` | one sentence per column: display only, the file is unchanged |
| `:view-hanging` | `on｜off` | hanging punctuation: stops and commas sit in the margin |
| `:view-numbers-fill` | `on｜off` | whether the line-number gutter has its own background (off by default, both layouts) |
| `:view-diagnostics` | `off｜basic｜full` | end-of-line diagnostics: off, basic or full |
| `:view-diff` | `on｜off` | change bar: marks lines that differ from git, beside the line number |
| `:view-blame` | `on｜off` | inline blame: after the cursor's line, who last committed it, when, and why |
| `:ghost-text` | `on｜off` | ghost text: when you pause in Insert, a local model's guess at the rest of the sentence shows in grey after the cursor |
| `:view-typewriter` | `on｜off` | typewriter: the cursor line stays centred |
| `:view-focus` | `on｜off` | focus: the current paragraph stays bright, the rest dims |
| `:view-meter` | `on｜off` | 平仄: the tone class of every character in the margin, and rhymes at line ends |
| `:view-punct` | `on｜off` | punctuation hints: show the full-width mark next to a half-width one |
| `:view-code` | `on｜off` | code highlighting: fenced code coloured by its language |
| `:view-line-breaks` | `on｜off` | line breaks: a faint ␊ after every line that ends in a line break |
| `:view-long-line` | `off｜<characters>` | stop colouring a line past this many characters |
| `:view-hud` | `off｜basic｜full` | cursor hint: off, pill, panel |
| `:preview` | `on｜off` | show or hide the typeset page: in a window beside the text, or in a browser when a window cannot be drawn |
| `:preview-window` | `on｜off` | the typeset page in a window beside the text, following the cursor (needs tinymist, and Ghostty or kitty) |
| `:preview-browser` | `on｜off` | typeset with a real typesetter and preview in a browser |
| `:preview-lock` | `on｜off` | lock this document's preview to it, so it stops following the focus; off, it follows again |
| `:preview-fit` | `width｜page` | how big the page window draws the page: as wide as the window, or whole |
| `:preview-theme` | `on｜off` | draw the preview's page in the theme's colours, the paper as the background and black as the text colour, or as printed |
| `:preview-vertical` | `on｜off` | set the Markdown preview vertically while the text window is vertical: columns from the right, as the vertical export sets them |
| `:redraw` `:preview-redraw` |  | clear the terminal and draw it all again: every window, and the previews at their windows' size now |
| `:render` | `off｜basic｜full` | how much is rendered: source, coloured, WYSIWYG |
| `:indent` | `off｜basic｜full｜<width, up to 8>` | first-line indent: `off` / `basic` (blank lines kept) / `full` (blank lines hidden), or a width |
| `:indent-tab` | `spaces｜tab` | what Tab types: spaces or a tab (Shift-Tab types the other) |
| `:indent-width` | `<width, 1–16>` | indent width: the spaces Tab types, and how far > and < shift |
| `:hard-wrap` | `<columns>` | hard-wrap to a width without changing content: the selection or the unit at the cursor; 0 joins each into one line; no number uses the hard_wrap setting |
| `:normal` `:norm` | `<keys>` | run keys as though typed in Normal mode; with a range, from the start of each line; ! leaves your own key bindings out |
| `:align` | `<character>` | align the selected lines on a character (= by default) |
| `:trim` |  | take the trailing spaces and tabs off every line; in Markdown two or more spaces stay as two (a line break), and code blocks are left alone |
| `:template` | `<template name>` | put a template in at the caret, in place of the selection; with no name, pick one from a list |
| `:sort` | `-r｜-i｜n｜u …` | sort several selections' texts, else the selected lines or every line; by code point, -r reversed, -i ignoring case, n by number, u unique |
| `:sort-sections` | `-k pinyin｜unicode｜number  -l 2-3  -r  --under` | order sibling sections by heading, each with its body and subsections; -k by pinyin (default), unicode or number, -l which levels, -r reversed, --under only the sections under the cursor's |
| `:split-join` |  | put the items in the brackets around the cursor one per line, or join them back |
| `:reflow` | `<columns>` | reflow the selection to a width (80 columns by default) |
| `:auto-pairs` | `off｜minimal｜basic｜full` | auto-close brackets: off, minimal, basic, full; no argument shows the current one |
| `:indent-hint` | `none｜color｜symbol` | what to show in the indent cells |
| `:table` `:ta` `:tab` | `<rows>x<columns>` | insert an empty table: `:table 3 4` is three rows by four columns, the first row headings; only on a blank line |
| `:table-render` | `off｜basic｜window` | table display: source, basic or window view; no argument shows the current one |
| `:table-check` |  | check the whole table: duplicate row names, wrong column counts, quotes that run on |
| `:table-rules` | `off｜color｜line｜<style> solid｜dash｜double` | column rules: how columns are separated |
| `:table-sort` | `<column> a｜d …` | sort by these columns: `sort 1 a 2 d` is column 1 ascending, then column 2 descending |
| `:replace` `:r` | `<path>` | search and replace |
| `:replace-buffers` `:rb` |  | replace across every open buffer |
| `:replace-working` `:rw` |  | search and replace in the working directory |
| `:replace-project` `:rp` |  | search and replace in the project |
| `:pipe-before` `:insert-output` | `<command>` | run a shell command and insert its output before the selection |
| `:pipe-after` `:append-output` | `<command>` | run a shell command and insert its output after the selection |
| `:read` | `<path>` | put a file's contents, or a shell command's output (`!cmd`), below the cursor's line |
| `:put` `:pu` | `<register>` | put a register's text on lines of its own below the cursor's line, :put! above it |
| `:delete` `:d` `:de` `:del` | `<register> <count>` | delete the cursor's line or the range's lines into a register, or a count of lines |
| `:yank` `:y` `:ya` | `<register> <count>` | copy the cursor's line or the range's lines into a register, or a count of lines |
| `:view-fold` |  | make a fold of the selected lines |
| `:keep-pipe` | `<command>` | keep the selections a shell command succeeds on |
| `:git-lazygit` `:lazygit` `:lg` |  | look at changes, stage and commit in lazygit; q comes back |
| `:files-yazi` `:yazi` |  | browse files in yazi; Enter opens the chosen files here |
| `:decimo` `:dm` | `<expression>` | evaluate an expression with decimo and put the result at the cursor |
| `:decimo-replace` | `<options>` | evaluate the selected text with decimo and replace it with the result |
| `:decimo-append` | `<options>` | evaluate the selected text with decimo and write = and the result after it |
| `:pipe-to` | `<command>` | pipe the selection to a shell command, ignoring the output |
| `:manual` |  | open the user manual in the browser |
| `:yuhao` |  | open the Yuhao input method website |
| `:search` `:s` `:grep` | `<path>` | open the search panel: across files, with more options |
| `:search-buffers` `:sb` |  | search every open buffer |
| `:search-working` `:sw` |  | search the working directory |
| `:search-project` `:sp` |  | search the project |
| `:sidebar-explorer` | `on｜off` | show or hide the file tree in the left sidebar; the cursor goes into it |
| `:sidebar-buffers` | `on｜off` | show or hide the open files in the left sidebar; the cursor goes into it |
| `:sidebar-outline` `:outline` `:out` `:ou` | `on｜off` | show or hide the outline in the left sidebar; the cursor goes into it |
| `:sidebar-outline-level` | `<level>` | how many heading levels the outline sidebar lists; `0` closes it; bare reports |
| `:sidebar-search` | `on｜off` | show or hide search in the left sidebar; the cursor goes into it |
| `:sidebar-links` | `on｜off` | show or hide the links in the left sidebar; the cursor goes into it |
| `:sidebar-info` | `on｜off` | show or hide the info panel in the right sidebar; the cursor stays in the text |
| `:table-detail` | `on｜off` | the record panel: show or hide it |
| `:table-numbers` | `on｜off` | the row of column numbers — what ␣t3/ and ␣t20,20g count with |
| `:table-header` | `on｜off` | whether the first row is a header or data |
| `:table-schema` | `write` | show the table schema; write saves it to datapackage.json next to the data |
| `:table-delimiter` | `<delimiter>` | read this file as a table split on that delimiter, and remember it; in a document, only the lines under the cursor; auto forgets (tab, space, comma, semicolon or a character) |
| `:table-hide` | `<column number>` | hide column N (not drawn, still read and written), and remember it |
| `:table-show` | `<column number>` | show hidden column N again |
| `:table-jump` | `<row name>` | go to the row with this name (`:table-jump 木`) |
| `:table-find` | `row｜column｜<text> <text>` | search: `row` by row (as `/`), `column` by column (as Space t / in a table) |
| `:paste-table` | `<format> [<format>]` | paste the clipboard's table as the named format; with two words the first is the source |
| `:convert-table` | `<format> [<format>]` | convert to the named format (csv, tsv, pipe); with two words the first is the source |
| `:wheel` | `<lines, 1–10>` | lines per wheel notch; `:wheel 1` is the terminal's own step |
| `:clipboard` `:reg` |  | paste menu: pick from the clipboard or past yanks (also Space, then a double quote) |
| `:clipboard-yank` `:clipboard-yank-join` |  | copy the selection to the system clipboard |
| `:clipboard-paste` `:clipboard-paste-after` |  | paste from the system clipboard |
| `:buffer` |  | open files: list, switch, close |
| `:buffer-next` `:bn` `:bnext` |  | next |
| `:buffer-previous` `:bp` `:bprev` |  | previous |
| `:buffer-close` `:bc` `:bclose` `:bd` `:bdelete` `:bw` `:bwipeout` |  | close this file (`buffer-close!` discards changes) |
| `:buffer-close-others` `:bco` `:bcloseother` |  | close every other file, keeping those with unsaved changes (`buffer-close-others!` discards them) |
| `:buffer-close-all` `:bca` `:bcloseall` |  | close every file, keeping those with unsaved changes (`buffer-close-all!` discards them) |
| `:format` `:fmt` |  | format this file as configured ([language.markdown] format = …) |
| `:run` | `<name>` | run the command configured for this language |
| `:run-in-terminal` | `<command>` | give a program the terminal, and come back when it ends |
| `:markdown-footnote` |  | footnote: next free number, with its note created |
| `:markdown-footnote-inline` |  | an inline note ^[…], kept in place |
| `:settings` `:set` `:se` `:set-option` | `<setting>` | settings page, each item explained; a change is written at once, u undoes it; vim's ft=python ts=2 set this file only |
| `:genda` |  | typing trainer: type the selection (or the whole file) in segments, timed, with speed, keys a second, code length and key accuracy |
| `:genda-next` |  | typing trainer: the next segment |
| `:genda-previous` |  | typing trainer: the previous segment |
| `:genda-retry` |  | typing trainer: type this segment again |
| `:genda-shuffle` |  | typing trainer: shuffle the article's characters; again puts them back |
| `:genda-copy` |  | typing trainer: copy the latest score line (or the one picked in the history) |
| `:genda-copy-history` |  | typing trainer: copy the whole history as a table (TSV, with a header row) |
| `:genda-history` |  | typing trainer: the history of scores; again goes back to typing |
| `:genda-length` | `10｜15｜25｜50｜100｜200｜500｜all｜<number of characters>` | typing trainer: characters a segment; all is the whole article |
| `:genda-whole` | `on｜off` | typing trainer: the whole article as one segment; on/off, bare flips; off goes back to the length chosen |
| `:genda-top` `:gt` | `<number of characters>` | typing trainer: the N most frequent Chinese characters in this file (500 by default) |
| `:genda-top-buffers` `:gtb` | `<number of characters>` | typing trainer: the N most frequent Chinese characters in every open buffer |
| `:genda-top-working` `:gtw` | `<number of characters>` | typing trainer: the N most frequent Chinese characters in the text files under the working directory |
| `:genda-top-project` `:gtp` | `<number of characters>` | typing trainer: the N most frequent Chinese characters in the project |
| `:genda-top-chars` `:gtc` | `<N>｜<M-N>` | typing trainer: Yume's common characters, by Yume's own frequencies: ranks 1 to N, or M-N (1-500 by default) |
| `:genda-hint` | `on｜off` | typing trainer: the next character's code under the article, from the current Yume scheme; on/off, bare flips |
| `:genda-auto` | `on｜off` | typing trainer: a finished segment brings up the next by itself; on/off, bare flips |
| `:genda-goal` | `off` | typing trainer: say the goal; off takes it all off |
| `:genda-goal-speed` | `off｜<characters a minute>` | typing trainer: goal, speed (after five off a mistake) of at least this many characters a minute; off or 0 takes it off |
| `:genda-goal-kps` | `off｜<keys a second>` | typing trainer: goal, at least this many keys a second; off or 0 takes it off |
| `:genda-goal-accuracy` | `off｜<%>` | typing trainer: goal, key accuracy of at least this percent; off or 0 takes it off |
| `:genda-goal-clean` | `on｜off` | typing trainer: goal, not one error; on/off, bare flips |
| `:genda-retry-wrong` |  | typing trainer: a segment of the characters the last one got wrong, put right or not |
| `:genda-retry-slow` |  | typing trainer: a segment of the last one's ten slowest characters |
| `:resume` |  | resume this directory's last session (adds files, closes none) |
| `:recent-files` |  | recent files in this project |
| `:recent-files-global` |  | recent files in all projects |
| `:git-changed` `:changed-files` | `<commit>` | files changed since a commit: without one, this branch's commits to choose from; with one, every file changed since it, each opened beside that version |
| `:recent-projects` |  | recent projects |
| `:tutor` |  | tutorial: copies the lesson into a file of your own to learn by editing |
| `:heading-numbering` |  | number a Markdown file's headings, or bring their numbers up to date, by the heading-numbering list the file names |
| `:heading-numbering-off` |  | take off the numbers the heading-numbering list gave a Markdown file's headings |
| `:heading-level-up` |  | make a heading one level bigger (one fewer # or =), with its subheadings; with a selection, each heading in it |
| `:heading-level-down` |  | make a heading one level smaller (one more # or =), with its subheadings; with a selection, each heading in it |
| `:heading-level` | `<level>` | make the cursor's heading level N (1 to 6), its subheadings moving by as many levels |
| `:help` `:h` | `chinese｜vertical｜table｜commands｜<topic>` | keys and commands, opened as a searchable file |
| `:export` `:ex` | `html｜typst｜epub｜docx｜csv｜tsv vertical｜horizontal｜hanging｜no-hanging｜ruby-html｜no-ruby-html｜ruby-typst｜no-ruby-typst｜ruby-markdown｜no-ruby-markdown｜turn｜jlreq｜page=｜font=｜<path>` | export as html, typst, epub or docx |
| `:export-as-preview` | `html｜pdf｜<path>` | export as the preview draws it: html or pdf for Markdown, pdf for Typst |
| `:diff` | `<path>` | this draft beside the file as saved, or another file, in two columns; bare again closes |
| `:diff-report` | `<path>` | show changes, by word rather than by line |
| `:diff-mark` `:select-for-compare` |  | mark this file; :diff-marked in another file puts the two side by side |
| `:diff-marked` `:compare-with-selected` |  | the marked file on the left, this one on the right, side by side |
| `:diff-get` |  | in a side-by-side view: take this change from the other column (vim's do) |
| `:diff-put` |  | in a side-by-side view: give this change to the other column (vim's dp) |
| `:diff-fold` | `on｜off` | in a side-by-side view: fold each long unchanged run to one row; bare again shows them |
| `:diff-swap` |  | in a side-by-side view: swap the two columns |
| `:diff-align` | `off` | in a side-by-side view: pin the caret's line beside a line of the other column; a selection pins both ends; off clears them |
| `:lsp-rename` | `<new name>` | rename the symbol under the cursor everywhere, via the language server |
| `:lsp-restart` |  | restart the current file's language servers |
| `:lsp-stop` |  | stop the current file's language servers until :lsp-restart |
| `:workspace-trust` |  | trust the programs this project folder carries itself (language servers in .venv, .pixi) |
| `:workspace-untrust` |  | forget whether this project folder's own programs may run, so it is asked again |
| `:workspace-exclude` |  | never run this project folder's own programs, and never ask |
| `:lsp-info` |  | list this session's language servers and how each stands |
| `:git-show` | `<commit>` | open a committed version read-only in the other window |
| `:git-diff` `:gd` | `<commit>` | this draft beside what git has, in two columns, HEAD unless a commit is named; bare again closes |
| `:git-diff-report` | `<commit>` | compare with git word by word; HEAD unless a commit is named |
| `:ruby` |  | edit the reading here |
| `:ruby-render` | `off｜basic｜full` | ruby display: source, coloured, or beside the text; no argument shows the current one |
| `:ruby-auto` |  | add readings by word (the selection or the whole file) |
| `:ruby-auto-rare` |  | annotate only characters missing from the mainland, Taiwan and Hong Kong common lists |
| `:ruby-html` | `on｜off` | recognise `<ruby>` |
| `:ruby-typst` | `on｜off` | recognise `#ruby(…)` |
| `:ruby-markdown` | `on｜off` | recognise `{漢字\|かんじ}` |
| `:ruby-format` | `html｜typst｜markdown` | rewrite the readings in another syntax |
| `:s/pat/rep/` |  | substitute in the selection; `%s` the file, `1,40s` a range; flags g i f c n t y j |
