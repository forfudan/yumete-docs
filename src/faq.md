# FAQ

## How do I change the interface language?

By default yumete follows your system's locale: a Taiwan, Hong Kong or Macau
locale gets traditional Chinese, any other Chinese locale gets simplified
Chinese, and everything else gets English. To choose one yourself, set it in
the config:

```toml
[editor]
language = "zht"   # "auto" (default), "zht" traditional, "zhs" simplified, "en"
```

`:language en` switches for the current session without a restart, and
`ye --lang=en` does it for one run. See
[Configuration](guide/configuration.md).

## Why do I get letters when I type, not Chinese?

The input method is off when yumete starts. `:yume` (`:yum`) turns it on; the
first time, it loads the scheme's code table. To have it on from the start:

```toml
[ime]
start = true
```

If it is on and you still get letters, it is in English (`[ABC]`): tap Shift on
its own, or `C-\` in terminals that cannot report a lone Shift (Apple's Terminal,
for one; `[editor] language_key` sets that key). See
[The input method](writing/ime.md).

## yumete crashed. Where is my work?

In the `drafts` folder of its data directory. Open the file again and yumete asks
whether to recover the copy, throw it away, or leave it for later; `:recover` asks
again, and opens what was typed in unnamed buffers. See
[The recovery copy](guide/files.md#the-recovery-copy).

## Something does not work. Where do I look?

`ye --health` prints what yumete finds on this machine: the config file and
whether it reads cleanly, the data directory and log, how the clipboard is
read, whether git, typst and pandoc are installed and what each is for, the
input-method tables, and each language's servers. `ye --health clipboard`,
`ye --health languages` or `ye --health rust` print one part. Inside the
editor, `:log-open` opens the log, where crashes, hangs, a file that could not
be saved and a language server that stopped are written.

## Where is the config?

| What | Where |
| --- | --- |
| Your config | `~/.config/yumete/config.toml` (`$XDG_CONFIG_HOME/yumete/` if set; `%APPDATA%\yumete\` on Windows) |
| A project's config | `.yumete/config.toml` in the project; its values override yours, key by key |
| Data, sessions, log | `~/.local/share/yumete/` (`$XDG_DATA_HOME/yumete/` if set; `%APPDATA%\yumete\` on Windows) |

`:version` shows the exact paths on your machine. `:settings` opens a panel of
every setting, saved as you change it; `:config-open` opens the file, and after
editing it `:reload-config` applies it and `:check-config` points out lines it
cannot read. See [Configuration](guide/configuration.md).

## Some cells have an amber background. What is that?

A hidden character is next to them: a zero-width space, a soft hyphen, a
byte-order mark, or a bidi control. A tinted space is a space that is not a
plain one, such as a no-break space. Put the cursor on the tinted cell and the
status line names the character. To turn this off:

```toml
[editor]
unicode_alarm = false
```

See [Checks and counts](writing/checks.md#invisible-characters).

## How do I hide the count on the status line?

Set `[editor] status_count = "off"`, or `"all"` to show it in code files too.
See [Settings](reference/settings.md).

## How do I make `ye` reopen yesterday's files?

`ye -r` reopens what was open last time in this project. Set
`[editor] session = true` to do it every time. See
[Files, saving and changes](guide/files.md).

## Can I use vim keys?

Yes. Set `[keys] preset = "vim"`. See [Coming from vim](from/vim.md).

## What is not there yet?

- **Reading marks** (the circles and dots used in classical texts). They can be
  drawn in the margin, but there is no markup for them yet.
- **Rotated Latin text in vertical layout.** A terminal cannot rotate letters,
  so a long Latin run stacks letter by letter down the column. A few
  half-width characters, four by default, can sit side by side in one square
  (see [Vertical layout](writing/vertical.md)), but not a sentence.
