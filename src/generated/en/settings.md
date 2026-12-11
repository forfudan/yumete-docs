<!-- Written by `ye --docgen`. Do not edit: change the editor and regenerate. -->

### layout

| Setting | Default | What it does |
| --- | --- | --- |
| `[editor] layout` | `"horizontal"` | **layout** — horizontal or vertical text (`horizontal` horizontal, `vertical` vertical) |
| `[editor] vertical_keys` | `"visual"` | **hjkl in vertical layout** — in vertical layout, whether hjkl follow the text or the screen (`logical` logical: h l by character, j k by line, `visual` visual: j k down/up, h l left/right) |
| `[editor] zong_length` | `0` | **column length** — characters per column in vertical layout; prose reads well up to about 32 (8–64; 0 = as tall as the window) |
| `[editor] zong_gap` | `0` | **column gap** — half-width cells between one column and the next (0–4) |
| `[editor] pages_vertical` | `1` | **pages, vertical** — how many bands a vertical page is split into (1–4) |
| `[editor] pages_horizontal` | `1` | **pages, horizontal** — how many columns the horizontal page is cut into, side by side (1–4) |
| `[editor] indent` | `0` | **first-line indent** — cells at the head of a paragraph; the Chinese convention is 2 (0–8; 0 = no indent) |
| `[editor] measure` | `0` | **text width** — lines wrap here; the rest is margin (0–400; 0 = as wide as the window) |
| `[editor] centre_measure` | `true` | **centre the text** — with a text width set, the text and its line numbers stand in the middle of the window, equal margins either side; off keeps them at the left |
| `[editor] scrollbar` | `true` | **scrollbar** — each window and preview keeps a column at its right, a tinted run in it showing where the page is in the file; blank while the whole file fits. Off gives the column back to the text |
| `[editor] heading_path` | `false` | **heading path** — each Markdown or Typst window keeps a row at its top naming the headings the cursor is under, the outermost first; a click on one goes to it. Previews, zen and code files have none |
| `[editor] hard_wrap` | `0` | **hard-wrap width** — what a bare :hard-wrap fills to; it rewrites the file's line breaks, not the display (1–400; 0 = unset) |
| `[editor] rulers` | `[]` | **rulers** — a faint stripe down each of these columns, such as 80 100 (1–400) |
| `[editor] tint_past` | `0` | **tint past** — a guide, not a break: everything past this column is tinted (0–400; 0 = no tint) |
| `[editor] soft_wrap` | `true` | **soft wrap** — long lines wrap on a horizontal page; off, they run past the right edge |
| `[editor] hanging_punctuation` | `false` | **hanging punctuation** — 。，、？！：；「」 hang in the margin instead of taking a cell |
| `[editor] margin` | `"dense"` | **margin** — when to show the lane for readings, emphasis and 平仄 (`never` never, `dense` when dense, `loose` when loose, `always` always) |
| `[editor] tatechuyoko` | `0` | **tatechuyoko** — half-width characters set across inside one cell, so a year is not one digit to a row (2–8; 0 = off) |
| `[editor] paper_ticks` | `0` | **paper ticks** — a faint tick in the margin every few cells, like manuscript paper (0–64; 0 = off) |
| `[editor] ambiguous_width` | `"auto"` | **ambiguous width** — whether East Asian ambiguous-width characters (— …) take one cell or two; change it if the cursor is misaligned (`auto` ask the terminal, `wide` two cells, `narrow` one cell) |

### marks

| Setting | Default | What it does |
| --- | --- | --- |
| `[editor] line_numbers` | `"absolute"` | **line numbers** — line numbers on the left; relative numbers count from the cursor, making jumps easy (`absolute` absolute, `relative` relative, `none` none) |
| `[editor] line_number_fill` | `false` | **line number background** — fill the line-number column with a faint background, not just the number |
| `[editor] diff_gutter` | `true` | **diff gutter** — mark lines that differ from git (or from the saved file) beside the line numbers |
| `[editor] diff_fold` | `false` | **fold unchanged lines in a diff** — in the side-by-side view, fold each long unchanged run to one row, keeping three lines either side of a change (:diff-fold) |
| `[editor] end_of_line_diagnostics` | `"off"` | **end-of-line diagnostics** — show language-server diagnostics at line end: off, basic (errors and warnings) or full (every level) (`off` off, `basic` basic: errors and warnings, `full` full: every level (errors, warnings, info, hints)) |
| `[editor] yank_flash` | `false` | **yank flash** — flash the copied text after copying |
| `[editor] selection_highlight` | `false` | **selection highlight** — light every other copy of the selected text on the screen; with several selections, the primary one's |
| `[editor] selection_highlight_case` | `"respect"` | **selection highlight case** — whether the copies lit must match the selection's case (`respect` respect, `ignore` ignore, `by_place` respected in code, ignored in prose and comments) |
| `[editor] selection_highlight_glyphs` | `false` | **selection highlight variants** — light simplified and traditional forms as one character (書 lights 书), apart from the search panel's switch |
| `[editor] indent_guides` | `false` | **indent guides** — a rule at each level of a code line's leading blanks, as helix draws them; code files only |
| `[editor] indent_guides_character` | `"│"` | **guide character** — the character the guides are drawn with, one cell wide |
| `[editor] indent_guides_skip_levels` | `0` | **skip levels** — how many outer levels go without a guide (0–8) |
| `[editor] indent_guides_scope` | `true` | **highlight current block** — the guide of the cursor's block is drawn darker |
| `[editor] word_level` | `"balanced"` | **segmentation** — how readily characters join into words: strict takes only the certain ones, loose whatever the dictionary has (`strict` strict, `balanced` balanced, `full` loose) |
| `[editor] word_mark` | `"color"` | **word boundaries** — how word boundaries are shown (`off` none, `color` colour, `ink` brightness, `tint` tint, `line` underline) |
| `[editor] code_highlight` | `true` | **code highlight** — highlight fenced code by its language; off, the block is one colour |
| `[editor] show_line_breaks` | `false` | **show line breaks** — draw a faint ␊ after every line that ends in a line break, to tell it from a soft-wrapped row |
| `[editor] show_ruby` | `false` | **show ruby** — show readings beside their characters. Off by default: the page shows the file as is |
| `[editor] indent_hint` | `"none"` | **paragraph mark** — on a vertical page, mark each paragraph start so breaks are easy to find (`none` none, `symbol` a mark, `color` colour) |
| `[editor] indent_symbol` | `"↵"` | **paragraph mark symbol** — the character for the paragraph mark; used when the indent hint is set to a mark |
| `[editor] table_rules` | `"line dash"` | **table rules** — how the column rules of a table are drawn (`line dash` lines and dashes, `line` lines, `line double` lines and double lines, `color` colour, `off` none) |
| `[editor] table_cell` | `"wash"` | **current cell** — the cell under the cursor in a table and the settings page: a faint ground with two gold rules, or a gold ground (`wash` wash and gold rules, `fill` gold fill) |
| `[editor] table_row_lines` | `0` | **row height cap** — how many lines a row of a table in its window view may take; the rest is cut and the last line ends in …, while the row under the cursor opens whole (1–99; 0 = no cap) |
| `[editor] unicode_alarm` | `true` | **suspicious characters** — tint the cell after a zero-width or bidi control, and any space that is not a plain space |
| `[editor] whitespace` | `"off"` | **whitespace marks** — a faint mark in the cells of spaces and tabs; boundary leaves out the single space between words (`off` off, `boundary` boundary: leading and trailing, tabs, runs of spaces, `selection` inside selections, `trailing` trailing, `all` all) |
| `[editor] whitespace_space_character` | `"⋅"` | **space mark** — the character a space is marked with, one cell wide |
| `[editor] whitespace_tab_character` | `"⇥"` | **tab mark** — the character in a tab's first cell, one cell wide |
| `[editor] maths_preview` | `true` | **maths preview** — while the cursor is in a formula, a popup below shows it typeset; needs Ghostty or kitty, and the typst command for Typst formulas |
| `[editor] maths_in_place` | `true` | **maths in place** — under :render full, a display formula on lines of its own shows typeset where it stands, and its source while the cursor is in it; needs Ghostty or kitty |
| `[editor] heading_folds` | `true` | **folds by heading** — On: each Markdown or Typst heading folds its section; all start open. Off: vim's, only folds made with zf. |

### preview

| Setting | Default | What it does |
| --- | --- | --- |
| `[editor] preview_fit` | `"width"` | **page window fit** — how the page window draws the page: as wide as the window and scrolled to the cursor, or the whole page (`width` width, `page` whole page) |
| `[editor] preview_theme` | `false` | **page window in theme colours** — the preview's paper in the background colour and its black in the text colour, in dark themes too; off, the page as printed |
| `[editor] preview_vertical` | `true` | **vertical preview** — while the text window is vertical, the Markdown preview runs in columns from the right, its Latin letters and digits set as the export sets them |
| `[editor] preview_font_family` | `""` | **preview fonts** — the fonts the Markdown preview and :export-as-preview are set in, written as the export fonts are; empty, the export fonts |

### interface

| Setting | Default | What it does |
| --- | --- | --- |
| `[editor] language` | `"auto"` | **language** — interface language (`auto` follow system, `zht` 繁體, `zhs` 简体, `en` English) |
| `[editor] scrolloff` | `5` | **scrolloff** — how many lines (columns, on a vertical page) to keep between the cursor and the edge (0–20) |
| `[editor] wheel_step` | `3` | **wheel step** — how many lines one notch of the wheel moves; 1 is the terminal's own step (1–10) |
| `[editor] mouse` | `true` | **mouse** — on: clicks, drags and the wheel go to yumete. off: the terminal keeps the mouse, and its own selection works |
| `[editor] picker_browse` | `false` | **browse pickers by key** — on: a picker opens on its list: j k move, / opens the filter line, h l walk folders, Esc or q closes. off: typing narrows the list at once |
| `[editor] mouse_hover` | `true` | **mouse hover** — the pointer resting on the status line, a cut sidebar row, a problem sign or a scrollbar mark shows what that cell cannot fit; never over the text |
| `[editor] mouse_hover_text` | `false` | **hover on text** — the pointer resting on a word of the text shows what Space k would show there; needs mouse and mouse hover on |
| `[editor] mouse_hover_delay` | `500` | **hover delay** — how many milliseconds the pointer rests before the panel shows (0–5000) |
| `[editor] tabs` | `"auto"` | **tabs** — the bar along the top that lists the open files (`auto` two or more, `always` always, `never` never) |
| `[editor] icons` | `"none"` | **icons** — a file's type before its name, in the pickers, the sidebar and the tabs (`none` none, `ascii` two letters, `nerd` Nerd Font glyphs) |
| `[editor] command_line` | `true` | **command line** — a line under the status line for commands, messages and key hints |
| `[editor] status_count` | `"text"` | **count on the status line** — the file's character count on the status line, and the selection's when there is one (`text` text files, `all` all files, `off` off) |
| `[editor] inactive_status` | `"line"` | **status line of other windows** — a window without the keys: a faded status line, or a thin rule with only the file name (`line` faded line, `rule` thin rule) |
| `[editor] hud` | `"full"` | **cursor hint** — what has been typed so far, beside the cursor. off: only at the right of the status line; basic: a pill in blank space, covering nothing; full: a panel under the cursor, covering the text. :view-hud changes it for this session (`off` off, `basic` basic, `full` full) |
| `[editor] key_menu_delay` | `500` | **key menu delay** — how many milliseconds a group key such as Space, g or z waits before the menu of what comes next is drawn. A quick sequence never sees it; a pause brings it up, and once up, the next level of the same sequence comes at once (0–5000; 0 = at once; -1 = never) |
| `[editor] char_info` | `true` | **character info** — show the code point of the character under the cursor at the right of the status line |
| `[editor] signature` | `true` | **name in the corner** — a quiet yumete at the right end of the command line while it is empty |
| `[editor] sidebar_buttons` | `true` | **sidebar buttons** — a block at each end of the tab line; a click opens or closes that side's sidebar |
| `[panel] rounded` | `true` | **rounded corners** — whether panel corners are round or square |

### colours

| Setting | Default | What it does |
| --- | --- | --- |
| `[theme] name` | `"ink"` | **theme** — which theme to use: ten are built in, chosen by name (墨香 and moxiang are the same) (`ink` moxiang: black, white-gold, gold and red ink; every other shade computed, `one-dark` one-dark: the scheme most VS Code users know; dark only, `github` github: GitHub's own scheme, as on the site and in VS Code; light and dark, `monokai` monokai: the classic Sublime Text scheme; dark only, `dracula` dracula: the purple-toned dark scheme; dark only, `tokyo-night` tokyo-night: soft blue-purple tones; light and dark, `catppuccin` catppuccin: pastels; Mocha dark, Latte light, `gruvbox` gruvbox: retro colours on warm brown; light and dark, `bw` heibai: black, white and grey only; weight, not colour, sets things apart, `morandi` morandi: muted, greyed colours; light and dark) |
| `[theme] mode` | `"auto"` | **dark / light** — dark or light theme; 'ask the terminal' follows its background (`auto` ask the terminal, `dark` dark, `light` light) |
| `[theme] ground` | `"paint"` | **background** — whether the editor paints the background or leaves it to the terminal (use the latter with a transparent terminal) (`paint` editor, `terminal` terminal) |
| `[theme] status_bar` | `"sunken"` | **status bar** — whether the two bottom lines look sunken or raised (`sunken` sunken, `raised` raised) |
| `[theme] fill` | `false` | **code background** — whether code blocks and quotes get a faint background |
| `[theme] inactive` | `100` | **inactive windows** — opacity of inactive windows, in percent: 100 does not dim, as in vim and helix (50–100) |
| `[theme] focus` | `50` | **focus mode** — opacity of other paragraphs in focus mode, in percent (10–100) |

### input method

| Setting | Default | What it does |
| --- | --- | --- |
| `[ime] scheme` | `"pinyin"` | **scheme** — which scheme to type with. Pinyin, Lingming and Xingchen are built in; the others need installing (`lingming` 靈明, `xingchen` 星陳, `qingyun` 卿雲, `riyue` 日月, `pinyin` 宇浩拼音) |
| `[ime] commit` | `"default"` | **commit mode** — when a finished code commits: on the next key, when only one candidate is left, or as a whole sentence (`default` scheme default, `delayed` delayed (頂字), `unique` unique, `fluency` whole-sentence) |
| `[ime] charset` | `"all"` | **charset filter** — which character set the candidates are limited to (`all` all characters, `common` common characters only, `tonggui` simplified only, `harmonic` traditional only) |
| `[ime] charset_sort` | `"common"` | **charset sort** — which characters come first among the candidates; a whole-sentence scheme orders its own (`original` original order, `common` common first, `tonggui` simplified first, `harmonic` traditional first) |
| `[ime] single_char` | `"both"` | **single characters, char by char** — whether the candidates offer words when committing character by character (`both` words and characters, `primary` characters first, `strict` characters only) |
| `[ime] sentence_single_char` | `"strict"` | **single characters, whole sentence** — whether the candidates offer words when committing whole sentences (`both` words and characters, `primary` characters first, `strict` characters only) |
| `[ime] start` | `false` | **turn the input method on at launch** — off by default: turn it on with :yume or Space z z when you need it. On: yumete starts in Chinese, for those who mostly write Chinese. |
| `[ime] learn` | `false` | **keep what yumete learns** — off by default: the Yume app's words, order and pins are read and nothing learned is written. On, yumete keeps its own files beside the app's and never writes the app's; :yume-words looks at them and deletes |
| `[ime] system` | `"auto"` | **move the system Yume input method aside in Normal mode** — while yumete reads the keys itself (Normal mode, the command line), ask the system's Yume input method to step aside, so it does not eat them (`auto` auto, `keep` leave it) |
| `[ime] others` | `"off"` | **move other input methods aside in Normal mode** — in Normal mode, switch other input methods (Squirrel, Sogou, fcitx) to English; on macOS switching back fails about one time in three (`off` leave alone, `aside` switch to English, `aside-and-back` switch to English and back) |
| `[panel] display` | `"box"` | **candidate position** — where candidates show while you type: a box by the cursor, the last line of the window, or the line below the cursor (`box` box, `bottom` bottom line, `inline` below the cursor) |
| `[panel] inline_preedit` | `"off"` | **preedit** — whether text being typed shows in the candidate bar or in the text, and if in the text, the code or the first candidate (`off` in the candidate bar, `composition` the code in the text, `preview` the first candidate in the text) |
| `[panel] page_size` | `6` | **candidates per page** — how many candidates a page lists (1–9) |
| `[panel] markers` | `"１２３４５６７８９"` | **candidate numbers** — the characters used for the nine candidate numbers |
| `[ime] annotation` | `"off"` | **annotation** — what shows beside each candidate: nothing, or an annotation mode; / while typing switches (`off` off, `multi` multi, `double` double) |
| `[ime] annotation_modes` | `{}` | **annotation modes** — which fields each mode shows. To add a mode, write [ime.annotation_modes.name] in the config |

### editing

| Setting | Default | What it does |
| --- | --- | --- |
| `[editor] word_completion` | `7` | **word completion** — after this many Latin letters, list words that appear in the open files; for Chinese characters, half as many (rounded up). C-n lists them at any time (0–20; 0 = off) |
| `[editor] completion_page_size` | `6` | **completion page size** — how many items the word, code and shell completion lists show at once (1–20) |
| `[editor] signature_help_docs` | `true` | **docs in signature help** — under the signature in Insert mode, the parameter being filled and the first paragraph of the function's docs; off, the signature alone |
| `[editor] auto_pairs` | `"basic"` | **auto-pairs** — typing an opening bracket or quote adds its closer; typing the closer then steps over it. minimal: () [] {}; basic: also the three ASCII quotes; full: every paired symbol (`off` off, `minimal` minimal, `basic` basic, `full` full) |
| `[editor] undo_steps` | `"insert"` | **undo steps** — insert: one u takes back a whole run of typing, as in vim and helix. sentence: a step at each sentence end (。！？, or . ! ? followed by a space or a line break) (`insert` insert, `sentence` sentence) |
| `[editor] indent_width` | `4` | **indent width** — how many columns > adds and < takes away, and how many spaces Tab types, when the file shows no indent unit of its own (1–16) |
| `[editor] tab_width` | `8` | **tab width** — a tab reaches the next multiple of this; code tables line up by it (1–16) |
| `[editor] tab_inserts` | `"spaces"` | **Tab inserts** — what Tab types in Insert mode; Shift-Tab types the other (`spaces` spaces, `tab` tab) |
| `[editor] smart_case` | `true` | **smart case** — when searching, ignore case unless the pattern has a capital |
| `[editor] fuzzy_search` | `false` | **fuzzy search by default** — whether the search panel's fuzzy switch starts on |
| `[editor] block_comment_lines` | `true` | **block comment marks on their own lines** — On: Space C over several whole lines in Markdown, Typst or HTML puts <!-- and --> on lines of their own. Off: as in helix, the marks go at the first line's start and the last line's end. |
| `[ghost_text] on` | `false` | **ghost text** — when you pause in Insert, a local model's guess at the rest of the sentence shows in grey; Tab takes it |
| `[ghost_text] server` | `"llama"` | **ghost-text server** — the program that answers: llama.cpp's llama-server, or Ollama (`llama` llama-server, `ollama` Ollama) |
| `[ghost_text] endpoint` | `"http://127.0.0.1:8080"` | **ghost-text model** — where the ghost-text server (llama-server or Ollama) listens, as http://host:port |
| `[ghost_text] model` | `""` | **ghost-text model name** — the model's name in Ollama, as ollama list shows it; llama-server ignores it |
| `[ghost_text] pause` | `500` | **ghost-text pause** — how many milliseconds of stillness before the model is asked (100–5000) |
| `[ghost_text] infill` | `false` | **ghost-text infill** — send the text after the cursor too, so the model fills in the middle; needs a model trained for it |

### files

| Setting | Default | What it does |
| --- | --- | --- |
| `[editor] reload_auto` | `true` | **auto reload** — reload the file when something outside changes it |
| `[editor] autosave` | `true` | **autosave** — keep a copy of unsaved files in the data directory to recover from a crash |
| `[editor] session` | `false` | **session** — when started with no file: a blank page, or continue with the files that were open last time, as `ye -r` (`--resume`) does |
| `[editor] remember` | `true` | **remember files and places** — when off, none of this is saved or read: the line each file was left on, recent files and projects, the last session |
| `[editor] history` | `true` | **keep a version at each save** — every save keeps a copy in the book's .yumete/history/ (files outside a book: in the data directory): all of today, one an hour for a week, one a day for sixty days, named ones for good. Nothing is kept with --private or when remember is off |
| `[editor] insert_final_newline` | `true` | **add a final newline** — on save, add a missing final newline in the file's own line ending; an empty file stays empty |
| `[editor] modeline` | `true` | **read vim modelines** — vim: set ft=… ts=…: in the first or last five lines of a file sets its type, indentation and hard-wrap width |
| `[editor] editorconfig` | `true` | **read .editorconfig** — .editorconfig files in a file's folder and above set its indentation, hard-wrap width and final newline, and a new file's line endings and encoding |

### export

| Setting | Default | What it does |
| --- | --- | --- |
| `[export] vertical` | `false` | **vertical export** — HTML and EPUB set vertically, right to left, whatever the editing window shows |
| `[export] vertical_latin` | `"turn"` | **Latin in vertical export** — how half-width letters and digits are set in a vertical HTML or EPUB export; the terminal's vertical page is not affected (`turn` all turned, `jlreq` as JLREQ and clreq) |
| `[export] hanging` | `false` | **hanging punctuation in export** — a stop at the end of a line hangs outside the text block |
| `[export] page` | `"a5"` | **export paper** — the paper a print is set on: a4 a5 a6 b5 b6 letter 16開 32開 大32開, or millimetres such as 130x184 |
| `[export] font_family` | `'-apple-system, BlinkMacSystemFont, "Segoe WPC", "Segoe UI", system-ui, "Ubuntu", "Droid Sans", sans-serif'` | **export fonts** — the fonts an HTML or EPUB export asks for, written as VS Code's markdown.preview.fontFamily |
| `[export] ruby_html` | `true` | **HTML ruby in export** — `<ruby>` in the source is exported as ruby |
| `[export] ruby_typst` | `true` | **Typst ruby in export** — `#ruby` in the source is exported as ruby |
| `[export] ruby_markdown` | `true` | **Markdown ruby in export** — `{漢字\|かんじ}` in a Markdown source is exported as ruby |

### keys

| Setting | Default | What it does |
| --- | --- | --- |
| `[keys] preset` | `"helix"` | **keymap** — whether the keys follow helix or vim (`helix` helix, `vim` vim) |
| `[keys] flavor` | `"basic"` | **Yumete keymap flavour** — what yumete changes over helix or vim. basic: the changes you can see, such as menus and new keys; full: also the items that change what a familiar key does, such as `d` and `c` deleting without cutting (`A-d` and `A-c` cut). `[keys.normal]` overrides it (`off` off, `basic` basic, `full` full) |
| `[keys] flavor_items` | `{}` | **flavour items** — each item of the Yumete flavour, one tick each. Enter or Space opens it |
| `[keys] inherit` | `true` | **sidebars and prompts use my keys** — a one-key command bound in `[keys.normal]` also works in a sidebar that has it, and one in `[keys.insert]` in the command line and pickers. `[keys.sidebar]` and `[keys.prompt]` override it |
| `[editor] language_key` | `"C-\\"` | **language key** — the key that switches Chinese/ABC on a terminal that cannot report a lone Shift |
| `[editor] which_wrap` | `"b"` | **keys that cross lines** — which keys cross a line end (vim keymap): b h l < > ~ |

