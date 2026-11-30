# Checks and counts

yumete can count what you have written, keep a daily log against a target, and
look over a manuscript for the slips that ordinary reading misses: two
spellings of one word, a quote mark that never closes, a character the printer's
font will not have, an English word spelt wrong. It also tells you what the character under the cursor is.

Each check opens its findings as a read-only list, one line each. Press `gf` on
a line to go to that place in the manuscript, or stay in the manuscript and press
`]q` / `[q` for the next / previous finding (`]Q` / `[Q` the last / first). They
walk the last list opened, from any file, and stop at its end.

## How words are counted

Counts follow Word's rule: each Chinese character is one, and each Latin word is
one. `我用 Rust 寫了 hello world。` counts 7. The status line, `:count`, the
daily target and `:count-progress` all count this way.

## The count on the status line

The status line shows how long the file is, after the cursor position:
`Ln 12, Col 5, Chr 5   3214 words`. With a selection it shows the selection's
count beside the whole: `120 / 3214 words`. In Insert mode the count stands as
it was and catches up when you leave it, so a key typed in a long book does not
recount the book. On a narrow window the count is the first thing to give way. The outline sidebar (`:sidebar-outline`) shows each heading's
count at its right edge, including its subsections.

```toml
[editor]
status_count = "text"
```

| Value | Where it shows |
| --- | --- |
| `text` (default) | Markdown, plain text and Typst; not code |
| `all` | every file |
| `off` | nowhere |

## `:count`

`:count` (or `:wc`) reports the whole file, or the selection if there is one:

```
the whole file  3214 words  2980 han  3302 characters (no spaces)  41 paragraphs
```

The first number is the Word-style count. The count on the status line is the
same number.

## A daily target: `:count-target` and `:count-progress`

```
:count-target 2000     set a goal of 2000 a day
:count-progress        how much today, how much in the book, how many days running
:count-target off      stop measuring against a target; the log goes on
```

`:count-progress` opens a list with one line per day, oldest first, and a bar
for that day's share:

```
2026-09-04  -260 字  －
2026-09-05  2440 字  ████████████＋
2026-09-06  1830 字  ███████████
```

The line under the status line sums it up: `1830/2000 字 today (91%), 62480 in
the book, 3 days running`.

`＋` marks a day over target. `－` marks a day you cut more than you wrote.
Without a target the bars are measured against your best day.

The log counts what changed between saves, so unsaved typing does not count
yet. "In the book" is the sum of every file's count at its last save. A day you
have not started yet does not break the run.

The log is a plain text file, `.yumete/progress.tsv` in the project. Each line
is a date, a file name, the count at the day's start and the count now,
separated by tabs:

```
目標	2000
2026-09-05	chapter-1.md	0	1830
2026-09-06	chapter-1.md	1830	2440
```

You may edit it to fix a mistake, delete a day, or merge two machines' copies.
A line it cannot read is skipped, not the whole file. Nothing is written until
you run `:count-target` or `:count-progress`; after that, every `:w` in the
project adds to it. To stop, delete the file.

## Two spellings of one word: `:check-usage`

Many words have two accepted spellings, such as 裏 and 裡, or 為 and 爲. A long
manuscript drifts between them, and no spell checker will notice, because both
are correct.

`:check-usage` compares the manuscript with itself. It reports a group only when
both spellings appear, and points at the places that use the less common one:

```
4: 「裡」 here (3), 「裏」 in the rest (400)
```

A manuscript that only ever writes one spelling gets no report. Pairs that mean
different things, such as 面 and 麵, are not in the built-in table.

Your book's own names are in no table, so add them in the config, one group per
string, the spelling to keep first:

```toml
[editor]
usage_groups = ["阿嬌 阿姣", "落霞鎮 落霞鄉"]
```

## Words you lean on: `:word-habit`

`:word-habit` lists the words this file uses more often than ordinary text
does, ranked by how much they stand out and how often they occur. A common word
such as 的 is never listed, because every text uses it at the usual rate.

```
12: 「然後」 47× — 4.2 times more often than ordinary text
```

The line number is where the word first appears. Names the frequency table does
not know, single characters, and words used fewer than three times are left
out. The word frequencies are the ones every build carries with 宇浩拼音 (see
[The input method](ime.md)).

## Punctuation: `:check-punct`

`:check-punct` looks for three things:

- a half-width `,` `.` `;` `:` `!` `?` `(` `)` next to Chinese text;
- `...` where Chinese uses `……`;
- an opening `「` `『` `（` `《` `〈` `【` that never closes.

```
1: half-width 「,」 should be 「，」
2: 「「」 is never closed by 「」」
```

Only marks touching a Chinese character are reported, so `3.14`, `1,000` and
English sentences are left alone. Inline code and code blocks are skipped. A
quote that runs over several paragraphs, opening `「` again at the head of each,
is not counted as unclosed. Brackets must close in the same paragraph.

`:view-punct on` shows the same hint on the page as you write: the right mark is
drawn beside the half-width one.

## Characters a font may not have: `:check-charset`

`:check-charset` lists characters that are in none of the four standard
character sets (mainland, Taiwan, Hong Kong, and the set for classical texts).
Your screen may show them fine, while the typesetter's font does not have them.

There is one line per character, not per place, with the first place it
appears, how many times in all, and its Unicode block:

```
37: 「𠮷」 is in no standard (CJK-B), occurrences in the file: 412
```

The check reads the character sets from the input method's data, so it needs a
scheme loaded (`:yume-scheme`). Without one it says there is no data. 〇 and 々
are never reported.

## Homophone slips: `:check-typo`

`:check-typo` lists places where one character looks like a slip for another
that sounds the same: a run of two to four characters that no word list knows,
which becomes a common word when one character is swapped for a homophone.
`:check-typo book` checks every Markdown file of the book, as
`:check-names book` does.

```
12: 「再接再勵」可能是 再接再厲
```

It is built to say little and be right. These are never listed: 的/地/得 and
在/再, characters that look alike but sound different, a pair where both are
words (權利 and 權力), a spelling the file uses three or more times, the book's
own names (left to `:check-names`), and anything `:check-spelling` skips.
Two-character slips are listed only when the sentence around them makes the
swap very likely, so some real ones are missed. The suggestion is written in the
file's own script.

It needs the 宇浩 word frequencies and readings, the same as `:word-habit`, and
says so when they are not there. Nothing runs while you type.

## English spelling: `:check-spelling`

`:check-spelling` lists the English words that the built-in American English
dictionary (en_US, from SCOWL) does not know. `:check-spelling book` checks every
Markdown file of the book, as `:check-names book` does.

There is one line per word, not per place, with the first place it appears and
how many times in all. `Teh` at the start of a sentence and `teh` inside one
count as the same word, and so does `Wenlan's` with `Wenlan`:

```
12: recieve (×3)
```

Only words of Latin letters in prose are checked. Chinese text, code (inline and
in blocks), maths, front matter, link targets, HTML tags, and web and e-mail
addresses are skipped. So are single letters, words with a digit or with a
capital after the first letter (`UTF8`, `JSON`, `LaTeX`), and names joined by
`.` `/` `_` (`config.toml`). A capital at the start of a word is read as the
start of a sentence, while a name such as `London` is known as it is written.

It only lists; it does not suggest a correction. To let a word through, add it
to `.yumete/words.txt` (`:word-list-local`), the list `:check-names` reads; every
Latin word on a line there is accepted, in any capitalisation. Nothing runs
while you type: the dictionary is loaded when you run the command and dropped
after it.

## Simplified and traditional: `:convert`

`:convert` converts the whole file between simplified and traditional forms,
using [OpenCC](https://github.com/BYVoid/OpenCC)'s conversion and dictionaries,
which are built into yumete: nothing needs to be installed.

```
:convert s t        simplified to traditional
:convert t s        traditional to simplified
:convert            list the codes and which pairs work
```

| Code | Form |
| --- | --- |
| `s` | simplified |
| `t` | OpenCC's plain traditional |
| `tw` | Taiwan |
| `hk` | Hong Kong |
| `jp` | Japanese shinjitai (converts with `t`, `c` and `g`; not with `s`, `tw` or `hk`) |
| `c` | mainland standard traditional forms |
| `g` | standard forms for classical texts |

`:convert!` also converts vocabulary between simplified and Taiwan
(`:convert! s tw` turns mainland computer terms into Taiwan ones, `:convert! tw s`
the other way). This changes the word count and cannot be reversed by converting
back, so it needs the `!`. Between simplified and Hong Kong only characters are
converted.

One conversion is one undo: press `u` to get the file back. Converting back the
other way is not an undo, since the round trip is not exact.

To convert only the selection, use the case group: under the helix keymap
`` ` `` then `s` (to simplified), `t`, `c`, `g`, `w` (Taiwan), `k` (Hong Kong)
or `j`; under the vim keymap the group is ``g` ``.

## What is the character under the cursor

The right end of the status line gives the code point of the character under
the cursor:

```
U+87ED
```

When a rare character shows as a box, this tells you whether the character is
wrong or the font is missing it; `Space n` tells you more about it, its
Unicode block included. On a narrow window the code point gives way before the
position does. `[editor] char_info = false` turns it off.

## Invisible characters

Some characters take no space on screen: a zero-width space, a soft hyphen, a
byte-order mark in the middle of the text, and the bidirectional controls that
can make text read differently from how it is stored (the "Trojan Source"
trick): the embeddings, overrides and isolates U+202A–202E and U+2066–2069, and
the marks U+200E, U+200F and U+061C, the set VS Code marks. The
cell after one of them gets an amber background. A space that is not a plain
space, such as a no-break space, has its own cell tinted. Put the cursor on the
tinted cell and the status line names what is there:

```
U+200B · ZERO WIDTH SPACE
```

The ideographic space U+3000, emoji joiners and the variation selectors that
pick a Chinese glyph are never marked. To turn the marks off:

```toml
[editor]
unicode_alarm = false
```

The settings panel has it under Marks.

## Spaces and tabs

`[editor] whitespace` puts a faint mark in the cell of a space or a tab, as VS Code's
`renderWhitespace` does. A space shows `⋅`; a tab shows `⇥` in its first cell and the rest
of it stays blank. The marks take the indent guides' colour and change nothing else: the
selection, the cursor and search hits are drawn as before. Horizontal and vertical pages both.

```
off         nothing (default)
boundary    leading and trailing blanks, every tab, and runs of spaces;
            not the one space between two words
selection   blanks inside a selection, every selection
trailing    blanks after a line's last other character (a line of blanks counts whole)
all         every space and tab
```

In Markdown, `trailing` shows the two spaces at a line's end that make a line
break inside a paragraph.

`whitespace_space_character` and `whitespace_tab_character` change the two marks; each must
be one character, one cell wide. Only the plain space and the tab are marked: a no-break
space or U+3000 is the Unicode alarm's business (above). The settings panel has all three under Marks.

## The sign beside the cursor: `:view-hud`

A command you have started typing, such as `3`, `2t` or `d3l`, is shown at the
right end of the status line and beside the cursor.

```
:view-hud full     a bordered panel under the cursor, over the text (default)
:view-hud basic    a small label in blank space nearby; covers nothing
:view-hud off      nothing beside the cursor
:view-hud          which one is on
```

The status line copy is always there. If you mind the panel covering the text
you are counting over, use `basic`. When the input method's candidates need the
same place, they win.

## A note beside the sentence

When the cursor stops on a footnote mark such as `[^1]`, the note floats in a
panel in the corner, with the line it is on:

```
That winter it snowed[^1] on the hill.
                              ╭ [^1]───────────────────────╮
                              │ The county records say so. │
                              ╰────────────────────line 11─╯
```

The panel keeps to the right and moves only up and down, so the start of each
line stays visible; in vertical layout it keeps to the bottom. It takes no rows
from the page. Annotations written `%%like this%%` get the same panel, so a long
one can be read without spreading the paragraph apart.

`gd` on the mark goes to the note, and `gd` there brings you back to the exact
character you left. If you move somewhere else in between, the way back is
forgotten.
