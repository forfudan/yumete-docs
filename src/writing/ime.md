# The input method

yumete has the engine of the 宇浩 input method, Yume, built in: you type a
code in Insert mode, pick a candidate, and it goes into the text, with no
system input method needed. The schemes, the codes, the candidate order and
the commit rules are those of 宇浩 on macOS and Windows.

## What it needs

The engine is always in yumete; the code tables (碼表) are data, and where
they come from decides which schemes you can use.

### The tables in every build

Every yumete binary carries the full tables of three schemes:

- **宇浩拼音**, with the word frequencies, the word list and the sentence
  model behind whole-sentence input. It is the scheme yumete starts with.
- **靈明** and **星陳**, with their words and short codes.

They come from the current 宇浩 release when yumete is built. The other
schemes (卿雲, 日月 and schemes you added to 宇浩 yourself) are not carried.

### Installed data

When the 宇浩 input method is installed on the same machine, yumete reads its
data, with nothing to configure: all of its schemes, the full tables with
words, and any schemes you added to 宇浩 yourself. It looks in:

- **macOS:** `~/Library/Application Support/Yume/` (and its `data/compiled/`),
  then the input method's app bundle, for one user or for the whole machine.
- **Windows:** `%APPDATA%\Yume\` (and its `data\compiled\`), and the
  `Resources\` folder beside the installed program.
- **Linux:** `yume/` under `$XDG_DATA_HOME` (by default `~/.local/share`), then
  `$YUME_DATADIR`, then `yume/` under each of `$XDG_DATA_DIRS` (by default
  `/usr/local/share` and `/usr/share`).

An installed file wins over the built-in one, file by file, so a data
directory that lacks one file (the sentence model, say) still gets that one
from the binary. An installed file this build cannot read, in an older or a
newer format, is passed over for the built-in one.

### Naming a directory yourself

Directories named in the config are searched first, in the order written
(`~` is expanded):

```toml
[ime]
data_dirs = ["~/tables/yume"]
```

For one run only, set `YUMETE_DATA_DIR` instead.

`~/.local/share/yumete`, yumete's own directory, is **not** searched for
tables; a table copied there is ignored.

`:yume-where` (`Space z W`) opens, as a buffer, every directory searched, in
order, and the files found in each; follow the paths with `gf`. The last line
says which table is in use now.

### When the table is loaded

The code table loads the first time you turn the input method on, not at
start-up; the status line says "loading the 碼表…" for that moment. The
language model behind word motions (`w`, `b`, `e`) is loaded either way. To
start with the input method on, in Chinese, so the first `i` types 漢字:

```toml
[ime]
start = true
```

## Turning it on and off

### The sign on the status line

The status line says what the input method will do with the next letter, in
every mode:

| Status line | State | What a letter does |
| --- | --- | --- |
| `[中 靈明]` | Chinese, with the scheme's name | starts a code |
| `[ABC]` | English | types itself |
| nothing | off | types itself, and the system input method is free to work |

In a narrow window the sign is the last thing the status line gives up: the
scheme's name goes first (`[中]`), after the code point, the count and the
position's third number.

### Two switches

**On or off:**

- `:yume on` turns it on, in Chinese. If no table is loaded yet, this loads
  the scheme named in the config first.
- `:yume off` turns it off and hands the keyboard back to the system.
- `:yume` (or `:yum`) and `Space z z` flip between the two: off becomes Chinese,
  and Chinese or English becomes off.

**Chinese or English, while it is on:** tap `Shift` on its own (press and
release it, with no other key). It does nothing while the input method is
off, and works in every mode: except in the settings panel, it sets what the
next `i` gives you.

English and off both let letters type themselves, but in English yumete keeps
the system input method out of the way, and when off it lets it work (see
[Using a system input method instead](#using-a-system-input-method-instead)).

### What the terminal must support

A Shift tap on its own is only visible to a program when the terminal speaks
the Kitty keyboard protocol. Ghostty, kitty, WezTerm, foot, Alacritty and
Konsole all do. Apple's Terminal does not. On Windows, yumete reads the
console's own key records instead, so a lone Shift works in Windows Terminal
and the classic console without the protocol.

When the terminal cannot report a lone Shift, yumete says so at start-up; use
the stand-in key, `C-\`, as in Emacs, which does exactly what a Shift tap
does:

```toml
[editor]
language_key = "C-\\"   # or "C-<char>", "A-<char>", "F1"…"F12", or "off"
```

`C-\` is the default and works in every terminal. Older terminals send the same
byte for `C-\` and `C-4`, so on those the two names are one key. Under the vim
keys `C-^` also switches while you type, as vim's Insert-mode `C-^` does; in
Normal mode it is vim's previous file.

## Choosing a scheme

A scheme (方案) is a way of turning keys into characters: 靈明, 星陳, 卿雲 and
日月 are shape-based (形碼); 宇浩拼音 is phonetic.

### `:yume-scheme`

```text
:yume-scheme              load the scheme the config names (宇浩拼音 by default)
:yume-scheme xingchen     switch to 星陳
:yume-s r                 the same idea, short: 日月
```

The names are `lingming`, `xingchen`, `qingyun`, `riyue` and `pinyin`. After
`:yume-scheme ` the menu lists every scheme found on this machine, with its
Chinese name beside it. Schemes you added to 宇浩 yourself appear at the end,
under a tag such as `custom.9a54773d` and the name their author gave them.

The command and the scheme can be shortened while the short form matches
only one thing: `:yume-s` is `:yume-scheme`, and `l`, `x`, `q`, `r` and `p`
are each enough for a scheme. A short form that matches two picks neither and
shows both in the menu: `:yume-a` could be `:yume-annotation` or
`:yume-autocompletion`.

A scheme whose table is not installed is refused, and you stay on the one you
had. `[ime] scheme` is the scheme you start in; it also takes a `custom.…`
tag:

```toml
[ime]
scheme = "xingchen"
```

### Built-in or installed

When a scheme has both, the installed table is used. To see which one a
surprising candidate comes from:

- `:yume-builtin` switches to the built-in table of the current scheme,
  whatever is installed. The next scheme you switch to is found as usual.
- `:yume-installed` (or `Space z t`) switches back to the installed table for
  the current scheme, and says so when none is installed.

`:yume-which` tells you which one is in use; see
[Troubleshooting](#troubleshooting).

### A table of your own

```text
:yume-table ~/tables/wubi86.dict.yaml
```

`:yume-table` loads any code table file: a Rime `.dict.yaml` as it is (五筆,
倉頡, 粵拼 and others), or a two-column text file you wrote by hand, with
either column order (`字<TAB>碼` or `碼<TAB>字`), tabs or spaces. It changes
the spelling only; the word frequencies and vocabulary still come from the
installed data.

A code or word longer than 255 bytes cannot be stored: such rows are dropped
and the reply ends with "N over-long rows skipped". A real table has none, so
the path probably points at the wrong file. If no row at all can be read,
yumete says so.

## Typing

### Codes and candidates

With the sign at `[中 …]`, a letter in Insert mode opens the candidate panel,
the code at its head and the candidates numbered below. 靈明, `wo`:

```text
╭─────╮
│wo   │
│１ 和│
│２ 辶│
│３ 𠂎│
│４ 𠂒│
│５ 𱍸│
│６ ⺧│
╰─────╯
```

### Keys while you type a code

| Key | What it does |
| --- | --- |
| `Space` | commit the highlighted candidate |
| `1`–`9` | commit the candidate with that number on this page |
| `;` / `'` | commit the second / third candidate (靈明 and the other 宇浩 schemes) |
| `=` / `-` | next page / previous page |
| `PageDown` / `PageUp` | next page / previous page |
| arrow keys | move the highlight and turn pages (see below) |
| `Backspace` | delete the last letter of the code |
| `Enter` | commit the code itself, as letters |
| `Esc` | cancel the code |
| `Tab` | show the character info for the highlighted candidate |
| a `Shift` tap | commit the code as letters, then switch to English |

A digit with no candidate under it on this page is swallowed. `;`, `'`, `-`
and `=` are the scheme's own keys: in a table of your own that uses one in its
codes, it is a code key. While a code is open, no key leaks through to the
editor, and the cursor does not move.

### Arrow keys

Two arrow keys move the highlight and two turn the page, by which way the
candidates run:

| Panel and layout | Next candidate | Next page |
| --- | --- | --- |
| `box`, horizontal text | `↓` | `→` |
| `box`, vertical text | `←` | `↓` |
| `bottom`, either layout | `→` | `↓` |
| `inline`, horizontal text | `→` | `↓` |
| `inline`, vertical text | `↓` | `←` |

The opposite keys go back, and moving past a page's last candidate goes on to
the next page.

### The character info on `Tab`

`Tab` shows the highlighted candidate's character info, as `Space n` does in
Normal mode: its 拆分, its code and more; for a word, its first character. It
floats beside the text, or goes into the Info sidebar if that is open; it does
not open the sidebar.

### The annotation beside each candidate

An annotation mode writes some of eight fields beside each candidate in the
box: 拆分, 全息拆分, code, reading, simplified and traditional, meaning,
character set and code point. yume's two modes come with yumete: `double` (二重)
is the 拆分 and the code, `multi` (多重) is every field but 全息拆分.

```text
1 沙 e     氵小丿 · Vi-Nxa-Ke · shā shà suō · 簡繁古臺港-CJK · 6C99
```

`/` while typing a code moves to the next mode, and after the last one turns
the annotation off, as in yume. `:yume-annotation double` picks a mode,
`:yume-annotation off` turns it off, `:yume-annotation next` does what `/`
does, and `:yume-annotation` on its own says which mode is on. `[ime]
annotation` is the mode a session starts in (`off` at the factory).

拼音 has no 字根 table, so it shows its own fields whatever the mode
(全息拆分, the reading, simplified and traditional), and `/` turns them on and
off; the status line says the pinyin annotation is on or off rather than
naming a mode. The mode you picked comes back when you switch to a shape
scheme.

The annotations start in one column, after the widest candidate, and the box
grows to hold them. When the window is too narrow, the fields at the end are
left out, whole, and `…` takes their place: the 拆分 comes first, so it is the
last to go.

The settings panel's input method group has a page for the modes
(`annotation modes`): one tick per field, per mode. A mode with nothing ticked
is skipped by `/`. To add a mode, give it a table of its own in the config:

```toml
[ime.annotation_modes.reading]
code = true
reading = true
```

The strip panels (`bottom` and `inline`, below) have no room for this; use
`Tab` there.

### When a character goes into the text

When a finished code commits is the commit method (上屏方式):

| Method | Name | What happens |
| --- | --- | --- |
| `delayed` | 延遲上屏 (頂字) | A finished code waits. The next key commits it when that key cannot continue the code. |
| `unique` | 唯一上屏 | A finished code with exactly one candidate commits at once. `auto` is another name for it. |
| `fluency` | 整句 | Type on. `Space` commits the whole sentence. Nothing commits on its own. |
| `default` | 預設 | The scheme decides. 靈明, for example, uses `delayed`. |

Set it with `:yume-commit delayed` (and so on), or `Space z m` followed by `d`,
`u`, `f`, or `0` for default. `:yume-commit` on its own says which method is in
force.

They are 宇浩's methods, with the same names. The one you pick stays when you
change scheme, until you choose `default` again; `[ime] commit` is the same
setting. 宇浩拼音 always types whole sentences, and says so when you set
another method.

### Prediction

Prediction (輸入預測) offers candidates before the code is complete.
`:yume-autocompletion on` and `off` set it, and `:yume-autocompletion` alone,
or `Space z y`, flips it.

### Character sets

Three settings, 宇浩's own with its names and defaults, decide which
characters the candidates hold and in what order.

- **Filter** (字集過濾): all characters (the default), common characters only,
  simplified only, or traditional only. A character outside the set is not
  offered at all.
- **Sort** (字集排序): which characters come first among a 形碼 scheme's
  candidates: original order, common first (the default), simplified first or
  traditional first. It does nothing in 宇浩拼音, and yumete says so.
- **Lanes** (整句字集軌): for whole-sentence input, each lane builds the
  sentence inside one character set, so a sentence keeps to one script. By
  default there are three: general standard (simplified), standard
  traditional, and Taiwan's common characters, with the simplified one first.
  The first lane gives the top candidate, and each other lane adds its own
  sentence when it differs, so `shuxuejiaoshou` offers both 数学教授 and 數學教授.
  A character outside a lane can still be typed; it only costs the sentence.
  `[ime] lanes` (config file only) is the list, first preferred, by default
  `["tonggui", "tongfan", "tai"]`; `[]` turns them off.

The commands are `:yume-charset`, `:yume-charset-sort` and `:yume-lanes` (and
[`Space z`](#the-space-z-menu) `0`, `s`, `g`); each says what is in force when
given nothing. A lane put first leaves the others in their order. `:yume-lanes`
also takes Yume's other four character sets (`common`, `harmonic`, `guji`,
`gang`) and adds that lane first, as `[ime] lanes` does. `:yume-lanes default`
puts the lanes back in their usual order.

### Candidates on a page

A page holds six candidates by default (`[panel] page_size`);
`:yume-menu-size 4`, from 1 to 9, changes it for this session. It is a
ceiling: a short window or a narrow strip holds fewer, and yumete never
numbers a candidate it could not draw.

## Where you can type Chinese

The input method works wherever you type text:

- Insert mode;
- the search line, `/`;
- the command line, `:`, once you switch it to Chinese (see below);
- the command search, `::`, which finds a command by what it does;
- the pickers, such as `Space f` for files and `Space b` for buffers;
- the `:ruby` line;
- the keys that wait for one character of the text: `f` and `F` (under the vim
  keys also `t` and `T`, and with an operator, as in `df` and `dt`), `r`, and
  the surround keys such as `ms` and `mr`. Type `f`, then a code, and the
  character you pick is the one `f` looks for. A punctuation mark finds both
  its widths, so `f)` stops on `)` or `）`, and `f"` on `"`, `“` or `”`: you
  need not switch to English to reach a bracket in code.

A prompt line that opens cancels any code you were typing. `:` and `::`
always open in English and hand back Insert mode's Chinese or English when
they close; `/`, the `:ruby` line and the pickers keep whatever you were
using. A Shift tap on a prompt line changes that line only.

### Chinese on the command line

The `:` line stays English until you switch it (Shift, your `[editor]
language_key`, or under the vim keys `C-^`), and the switch holds for that
whole line only; yumete never switches it for you. The marker at the right end
of the line, `[ABC]` or `[中 靈明]`, says which one you are in. For example,
`:%s/` then Shift, `de` Space for 的, `/`, `di` Space for 地, then Shift, `/g`
and Enter replaces 的 with 地 everywhere.

A few keys work differently on this line:

- Punctuation stays ASCII even in Chinese; a code you are typing is committed
  first, so `de/` gives
  `的/`. For a full-width mark, use the shortcut symbols: `;` then `,` gives
  `，`. While you are typing a code, `;` `'` `-` `=` keep the job your scheme
  gives them, such as picking the second candidate.
- `:` on an empty line opens the command search, `::`, in Chinese too.
- With a code half typed, Enter puts the code itself on the line and does
  not run the command, as it does in Insert mode. Esc or `C-c` clears the
  code, and a second Esc closes the line. Keys that edit the line or step
  through its history, such as `C-u`, `C-w` and `C-p`, do nothing until the
  code is finished or cleared.
- A line emptied goes back to English.

The settings panel's `:` line does not take Chinese. If you use only your
system's input method, with yumete's switched off, the system input method
still stays out of the way on the `:` line, so `:w` is never caught by it.

## The candidate panel

**Where the candidates are drawn** (`:yume-panel`) and **where the code is
shown** (`:yume-inline-preedit`) combine freely.

### Where the candidates are drawn

`:yume-panel box`, `bottom` or `inline`, or `Space z p` followed by `b`, `m` or
`i`. `:yume-panel` on its own says which one is on. In the config it is
`[panel] display`.

**`box`** (the default) is the bordered list beside the cursor, one candidate
per line, with room for annotations.

**`bottom`** puts the candidates in a row on the window's command line, left to
right in either layout, covering no text:

```text
1  第一行。
2  第二行。
~
 INS   [中 靈明] b.md   Ln 1, Col 1
wo  １ 和  ２ 辶  ３ 𠂎  ４ 𠂒  ５ 𱍸  ６ ⺧
```

If there is no command line (`[editor] command_line = false`, or a window too
short for it), the candidates go on the status line while you type.

**`inline`** puts the same row over the line under the one you are writing,
or the line above when there is none below. In vertical layout it is the
column to the left of the one you are writing, read downward.

```text
1  第一行。
wo  １ 和  ２ 辶  ３ 𠂎  ４ 𠂒  ５ 𱍸  ６ ⺧
```

The two strips work like the box but show only the number and the candidate;
use `Tab` for the rest. The box is used whatever the setting while you type
into `/`, `::` or a picker, inside a panel's input field, and in a table
grid.

### Where the code is shown

`:yume-inline-preedit off`, `composition` or `preview`, or `Space z e` followed
by `o`, `c` or `p`. On its own, the command says which one is on. In the config
it is `[panel] inline_preedit`.

- **`off`** (the default) keeps the code out of the text. It stands at the head
  of the candidates: the first line of the box, or the left end of the strip.
- **`composition`** writes the **code** into the text, where the character will
  go, and not in the panel.

  ```text
  1  wo第一行。
  ```

- **`preview`** writes the **highlighted candidate** into the text, where it
  will go, with the cursor after it. The code is not shown anywhere.

  ```text
  1  和第一行。
  ```

Three combinations people use most:

| Panel | Code | Result |
| --- | --- | --- |
| `box` | `off` | the bordered list with the code at its head |
| `bottom` | `composition` | the code in the sentence, the candidates along the foot |
| `bottom` | `preview` | the candidate in the sentence, the candidates along the foot |

What the preedit draws is not in the file until you commit, but wrapping,
line-break rules and the cursor count it as text. In a `/` search, and with
more than one selection, it stays in the panel.

### How the panel looks

- **Colours** come from the theme, as the completion menu's do. The code, the
  numbers and the annotations are grey, the keys still owed after a candidate
  are gold, and the highlighted candidate is a gold bar across the whole panel.
  See [Themes](../guide/themes.md).
- **Numbers** are the full-width digits `１２３…` by default. `[panel] markers`
  sets your own, in order. Each must be full width (two cells), or the columns
  come apart: `１２３` and `㊀㊁㊂` work; `123` and `①②③` do not.
- **Corners** are rounded by default. `[panel] rounded = false` makes them
  square.
- **In vertical layout** the candidates run right to left, the same direction
  as the text they will join. The code reads downward in the rightmost column.

## Quick symbols on `;`

With no code open, `;` opens a chart of punctuation: each letter commits one
mark.

```text
╭────────────────────────────────────────────────────╮
│快捷符號 — press a letter to commit it              │
│a ：「  b ～    c ！    d 」    e ”     f 『    g 』│
│i ·     j 、    k 〔    l 〕    m 》    n 《    o ␣ │
│q ：“   r ‘     s 「    t ’     v ？    w “     x ……│
│z ——    ; ；    , ，    . 。    $ ￥    ` `         │
╰────────────────────────────────────────────────────╯
```

The letters are laid out by where they sit on the keyboard:

| Keys | Commit |
| --- | --- |
| `q w e r t` | `：“` `“` `”` `‘` `’` |
| `a s d f g` | `：「` `「` `」` `『` `』` |
| `z x c v b` | `——` `……` `！` `？` `～` |
| `i j k l` | `·` `、` `〔` `〕` |
| `m n o` | `》` `《` and a full-width space (shown as `␣`) |

Five more keys on the chart are fixed: `;` `,` `.` give the full-width `；，。`,
`$` gives `￥`, and a backtick gives itself.

To leave the chart:

- press a letter, which commits its mark;
- press `;` again, or `Space`, to commit `；` itself;
- press `Esc` or `Backspace` to close it without committing anything;
- press any other key, which closes the chart and then acts as if you had just
  pressed it.

The chart is 宇浩's, with the same keys as in its system input method. A
scheme that uses `;` as a code key moves it to another lead key. While a code
is open, `;` is not the chart: in 靈明 it commits the second candidate.

## The `Space z` menu

In Normal mode, `Space z` opens the input method's own menu.

| Keys | What it does | Same as |
| --- | --- | --- |
| `Space z z` | turn the input method on (in Chinese) or off | `:yume` |
| `Space z m` then `0` `d` `u` `f` | commit method: default, delayed, unique, fluency | `:yume-commit` |
| `Space z p` then `b` `m` `i` | candidates: box, bottom, inline | `:yume-panel` |
| `Space z e` then `o` `c` `p` | code shown: off, composition, preview | `:yume-inline-preedit` |
| `Space z y` | turn prediction on or off | `:yume-autocompletion` |
| `Space z i` | pick a scheme from the list | `:yume-scheme` |
| `Space z n` | switch to the next scheme that can load, installed or built in; the rest are skipped | |
| `Space z 3`–`9` | candidates on a page | `:yume-menu-size` |
| `Space z /` | the next annotation mode beside the candidates | `:yume-annotation next` |
| `Space z 0` then `a` `c` `s` `t` | character filter: all, common, simplified, traditional | `:yume-charset` |
| `Space z s` then `o` `c` `s` `t` | character sort: original, common, simplified, traditional first | `:yume-charset-sort` |
| `Space z g` then `j` `f` `t` | put the simplified, traditional or Taiwan lane first | `:yume-lanes` |
| `Space z b` then `p` `l` `x` | switch to the built-in 宇浩拼音, 靈明 or 星陳, whatever is installed | `:yume-builtin` |
| `Space z d` then `b` `p` `s` | 单字派 for the current commit method: 字词同出, 主单副词, 严格单字 | `:yume-single-char` |
| `Space z t` | use the installed table | `:yume-installed` |
| `Space z w` | which scheme and table are in use | `:yume-which` |
| `Space z W` | where the data is | `:yume-where` |

Where 宇浩 has a Control-Shift shortcut for the same thing, the letter after
`Space z` is the same letter: `m` for ⌃⇧M (commit method), `y` for ⌃⇧Y
(prediction), `n` for ⌃⇧N (next scheme), `0` for ⌃⇧0 (character filter), and
the digits for ⌃⇧3 to ⌃⇧9 (page size). Where 宇浩's shortcut steps through the
values, yumete's lists them to pick from. `Esc` closes the menu. A key it does
not know shows the list again.

## The Yume app's words

If the Yume app is installed, yumete reads the words you taught it (用户词库,
including the shared 拼音 dictionary), your 固顶 pins and your 调频 order (used when
the scheme's adaptive ordering is on) — read only; yumete never writes the
app's files. They are read again when the app saves them. What yumete itself
learns (new words, shorter codes, the choices it counts, pins set in yumete) is
kept only when `[ime] learn = true` (off by default), in yumete's own folder
(`~/.local/share/yumete/yume/<scheme>/`), and holds only what yumete learned.
The two are combined while you type without either overwriting the other: words
from both, 调频 counts added together (the app's 5 and yumete's 2 count as 7),
and yumete's pins after the app's. A change made in the app shows at once. With
learning off, yumete's existing files are still read. `:yume-where` lists which
files were read, how many entries each holds, and whether learning is on.

`:yume-words` (or `Space z u`, like the app's ⌃⇧U) opens a page of what yumete
learned: 词库, 调频, 固顶, and 拼音调频 for schemes with a shared pinyin
dictionary. `Tab` also shows the app's entries, greyed and read only. `d`
deletes yumete's copy of the row under the cursor (a whole word in 词库), in
its file and in the input method at once; an entry the app also has stays, as
the app's. `u` puts deletions back, latest first, until the page closes. `y`
copies the row, `Y` the list as TSV, `/` searches, typed in whichever of 中
and ABC you were in; `s` shows the next scheme's entries without changing the
scheme you type with; `q` closes.

**单字派** works as in the app, with its own setting for each way of
committing: `[ime] single_char` when committing character by character (延迟,
唯一; `both` by default) and `[ime] sentence_single_char` in 整句 (`strict` by
default, as in the app). `primary` (主单副词) still shows the words listed in
`[ime] word_show` (any of `two`, `three`, `four`, `longer`, `whitelist`);
your own words always show. `:yume-single-char` alone steps to the next value
for the current way of committing; `:yume-single-char strict` names one. The
setting is yumete's own: the app's choice is not read.

## Using a system input method instead

The system input method takes each key before the terminal does, so in
Normal mode `j` would open its candidates. yumete asks it to stand aside
whenever yumete reads the keys itself, and gives the keyboard back when it
does not.

### When yumete stands it aside

| Status line | Normal mode and the `:` line | Insert mode and other typing places |
| --- | --- | --- |
| `[中 靈明]` | stand aside | stand aside |
| `[ABC]` | stand aside | stand aside |
| nothing | stand aside | **leave it alone** |

On the `:` line it stands aside even when you switch the line to Chinese,
and moving the cursor along the line never tells it anything.

The bottom row is how you use a system input method, for Japanese or any
other language too: `:yume off`, or never turn yumete's on (with the default
`[ime] start = false` nothing is loaded until you ask).

### What yumete does for 宇浩

yumete sends 宇浩's own "modal suspend" signal, the one `yume-mode off` and
`yume-mode on` send for helix and vim.

While suspended, 宇浩 passes every key to the terminal untouched. It does not
switch the input source or change its own Chinese or English state, and it
stands aside for the program that asked alone, so switching to another window
gives nothing back and needs nothing.

yumete gives the keyboard back:

- when you quit, including after a crash, and on macOS when the terminal
  window closes;
- when `:!` hands the screen to another program.

If yumete is killed without a chance to say so (for example, with `kill -9`),
宇浩 on macOS notices that the program is gone and resumes on
its own.

### Other input methods, and Linux

Other input methods (Squirrel, Sogou, Apple's, Kotoeri, fcitx5, ibus) can only
be stood aside by switching the system to its English layout, which yumete
does only if you ask:

```toml
[ime]
others = "aside"   # "off" (default), "aside" or "aside-and-back"
```

- `aside`: in Normal mode and on the command line, yumete switches to English.
  It does not switch back; you do, when you want to type with that input
  method again.
- `aside-and-back`: it also switches back to the input method you had where
  text is typed. On macOS this fails about one time in three, with no error,
  for every input method built on Apple's input method kit (measured with 宇浩
  and Squirrel alike, even in TextEdit); the letters then arrive as letters,
  and switching input methods once recovers.

With `others` off, the first time an input method types 漢字, kana or hangul
in Normal mode, yumete says once that an input method typed it and that
`others = "aside"` switches to English there.

On Linux it uses `fcitx5-remote` (or `fcitx-remote`) and `ibus`, which also
stands aside 宇浩's own fcitx5 add-on, which has no modal suspend yet. ibus is
switched to your first keyboard layout, so a German keyboard stays German. Nothing is
switched over SSH, where the input method is not the one in front of you.
Windows is not covered yet.

If yumete is closed with the terminal window, the system stays on English.

To stop yumete from sending the signal at all:

```toml
[ime]
system = "keep"   # "auto" (default) or "keep"
```

### Coming back to find the system input method on

When 宇浩 comes back on by itself and swallows keys in Normal mode, press
`Esc` once more: an `Esc` with nothing else to do (no selection to drop, no
panel to close) sends the request again.

## Settings

Every `[ime]` and `[panel]` setting, with its default and values, is in the
settings panel's input method group and in
[Settings](../reference/settings.md); `[ime] lanes` and `[ime] data_dirs` are
in the config file only (above). `[panel] ink` and `[panel] paper` are still
accepted in old config files, but they have no effect.

A complete example for someone who types Chinese every day:

```toml
[ime]
scheme = "lingming"
start = true
commit = "default"

[panel]
display = "bottom"
inline_preedit = "composition"
page_size = 6
```

## Commands

The `:yume-*` commands are in [Commands](../reference/commands.md). Each one
that takes a setting says what is in force when given none. `:yume-commit`,
`:yume-annotation` and `:yume-autocompletion`, and `Space z m`, `y` and `/`,
need a loaded table and say so without one; the panel commands do not.

## Typing practice (`:genda`)

`:genda` opens a typing trainer (跟打器) on the selection, or on the whole file
when nothing longer than one character is selected. The article stands in the
panel at the top right, cut into segments of 25 characters
(`:genda-length 10`, `15`, `25`, `50`, `100`, `200`, `500` or `all`); you type
it in the pad below, with the built-in input method or the system's; under the
pad, the **成绩** table lists the results.

```
:genda                     the selection, or the whole file
:genda-top 100             the 100 most frequent Chinese characters of this file
:genda-top-buffers         … of all open files (500 when no number is given)
:genda-top-working         … of the text files under the working directory
:genda-top-project         … of the project
:genda-top-chars 500       Yume's 500 most common characters, by Yume's own frequencies
:genda-top-chars 501-1000  … ranks 501 to 1000 (gtc for short; 1-500 when no number is given)
```

`:genda-top` counts this file's own characters; `:genda-top-chars` takes ranks
of Yume's frequency list, and says how many characters the list has when the
ranks go past its end.

A segment ends when it is as long as the article's segment and its last
character is right; wrong characters are counted, and each costs five
characters of speed (错一罚五), so the speed reads `penalised/plain`. After a
segment the command row says its number and speed (`第2段 速度85.71`), and `y`
copies the whole score line: speed, 击键 (keys a second), 码长 (keys a character),
字数, 错字, 用时, 回改, 键准, 打词 and 重打. The 成绩 table under the pad shows this session's
segments newest first, the latest in gold, then earlier records from the
history dimmed; a narrow window drops the article, the time, 打词, 键准, 回改 and 当量
first, and under 24 rows the table is hidden. `Tab` shows the whole history.
`y` copies the score line with every detail the history shows (pairs,
alternation rate, alternating and same-hand counts, the most-struck key, when
measured); `Y` copies the whole history as TSV with a column for every field,
an unmeasured field left empty. The key counts need the built-in input method,
which sees every key; under a system input method the terminal sees only what
it commits, so those fields stay empty.

| Key | What it does |
| --- | --- |
| `F3` | type the segment again |
| `C-p`, `C-u` | the next or the previous segment |
| `C-l` | shuffle |
| `C-o` | switch between the chosen segment length and the whole article as one segment (`:genda-whole`); either way the article starts again |
| `Tab` | the history; there `j`/`k` pick a row, `y` copies its score line, `Y` the whole history as TSV, `d` deletes the picked record from the history and `u` brings back what `d` deleted, latest first, until you leave the history |
| `Esc` | clear the code being typed; with none, pause. Paused, `Enter` goes on, `y` copies the score line, `q` or `:q` closes; another `Esc` stays paused |

`:` opens the command line while you type too; the clock stops while it is open
and runs on when it closes. Where the next character to type is a colon (`:` or
`：`), or while a code is being composed, `:` types instead: press `Esc` first.

`:genda-next`, `:genda-previous`, `:genda-retry`, `:genda-shuffle`,
`:genda-copy` and `:genda-copy-history` do the same from the `:` line. The
history is kept in `genda.jsonl` in the editor's data folder.

With the built-in Yume holding the keys, the page also measures **当量**, the
mean key-pair speed equivalent of the keys you pressed, by the table of 陈一凡,
张鹿 and 周志农 (letters, `;` and Space; other pairs are left out). It sits under
码长 in the 本段 box and after 码长 in the score line. The history shows the
rest for the picked row: the number of pairs counted, the left/right-hand
alternation rate with its alternating and same-hand counts (a pair with Space
counts half to each), and the most-used key. Under the system's input method
these read "—".

The score line also gives **峰值**, the best stretch of at least ten
characters, from the end of one commit to the end of another, and **停留**, the
longest wait before a commit and what it brought, such as `停留[玄黄]2.00s`.

`:genda-hint` (or `C-t`) shows the next character's quickest code in the
current Yume scheme on the article box's bottom edge; a candidate other than
the first is followed by its place (`gd 2`). `:genda-auto off` keeps a
finished segment on screen until `Enter`. A goal holds the page on a segment
until it is met: `:genda-goal-speed 120`, `:genda-goal-kps 6`,
`:genda-goal-accuracy 98`, `:genda-goal-clean`; `off` takes one off,
`:genda-goal off` all of them, and `:genda-goal` alone says the goal. A missed
goal retypes the same segment.

After a segment, `:genda-retry-wrong` (`C-e`) types the characters you got
wrong, including ones you corrected, and `:genda-retry-slow` (`C-s`) the ten
slowest; then the article goes on where it was. In the pad, characters that
came in a word are drawn in gold. The 累计 box and the history's title add up
today's characters and time, all characters and days, and the current streak
of days.

## Troubleshooting

### Ask first: `:yume-which`

`:yume-which` (or `Space z w`) answers in one line:

```text
靈明 · 碼表 ~/Library/Input Methods/Yume.app/Contents/Resources/schemes/lingming.ytab · annotation off · commit delayed (頂字)
```

That is the scheme, the table file it is reading, the annotation mode, and the
commit method in force. If the panel is not the box, or the code is
not shown in the default place, it adds that too. For the built-in table, the
table part says `出廠自帶` followed by the time that table was built, so you know
how old it is.

If no table is loaded, it says so, and tells you that `:yume-scheme` loads one.
If the binary carries no built-in table either, it tells you to install the
data first.

### Letters type themselves and nothing appears

Look at the status line.

- **No sign at all.** The input method is off, or no table is loaded. Run
  `:yume` or press `Space z z`.
- **`[ABC]`.** You are in English. Tap Shift, or press `C-\`.
- **`[中 …]` but no candidates.** Check where the panel is (`:yume-panel`). With
  `bottom`, the candidates are on the last line of the window. With
  `preview`, the code is not shown anywhere, only the candidate.

### Shift does nothing

The input method is off, or the terminal cannot report a lone Shift
([What the terminal must support](#what-the-terminal-must-support)); use
`C-\`. On Windows, a terminal that only sends text through the console may not
pass a lone Shift on.

### "No 碼表 installed for …"

The scheme you asked for has no table on this machine, and yumete stayed on the
one you had. Install the 宇浩 input method, or name the directory that holds
your tables in `[ime] data_dirs`. Then run `:yume-where` to check that yumete
finds it.

### The candidates look old, or wrong

`:yume-which` shows which table is answering. If it is a table you did not
expect, `:yume-where` lists every place searched, in order, and the first one
holding a file wins. Each file is listed with the format stamp it carries.

To tell whether the built-in or the installed table is at fault, switch between
them with `:yume-builtin` and `:yume-installed` and type the same code.

### The annotations disappeared

The data's binary format follows the engine. After an update, an older data
directory can look complete while the engine refuses some files. `:yume-which`
adds a line at the end when that happens, naming the file and what the engine
expected. Update or reinstall the 宇浩 data to fix it.

### Keys are swallowed in Normal mode

The system input method is active in the terminal.

- With 宇浩 on macOS or Windows, press `Esc` once more in Normal mode. yumete
  asks it to stand aside again.
- With another input method, or on Linux, switch the system input method to
  English yourself.
- If you set `[ime] system = "keep"`, yumete never asks; set it back to
  `"auto"`.
