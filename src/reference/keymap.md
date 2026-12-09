# Keymap

What a key does is settled in three layers, each laid over the one before:

1. **The keymap**: helix's, the default, or vim's (`[keys] preset = "vim"`,
   or `:keymap vim` for this session).
2. **The Yumete flavour**: what yumete adds to either keymap. It is on at its
   `basic` level unless you change it.
3. **Your own bindings**, under `[keys.normal]`, `[keys.insert]` and the
   rest of [Key remapping](../guide/remapping.md).

Each layer has its own page:

- [helix keymap](keymap-helix.md): helix's keys as yumete has them, with the
  flavour off.
- [vim keymap](keymap-vim.md): vim's keys, the same way.
- [The Yumete flavour](flavor.md): each item yumete adds, its level, and
  every key it changes under each keymap.
- [What follows your keymap](keymaps-and-yumete.md): which behaviours follow
  helix or vim, and which are yumete's under either.

[Bindable commands](actions.md) goes the other way round: every command by
name, with the keys that reach it under both keymaps with the flavour as it
comes. Every `:` command is in [Commands](commands.md).

The tables on these pages are written by the editor itself (`ye --docgen`)
from the tables its keys run on, so a key listed is a key the editor has.

## Writing keys down

`C-w` is Ctrl and `w`; `A-d` is Alt and `d`. `Space f` is the space bar,
then `f`. Two keys written together, such as `gg`, are pressed one after
the other. A key that opens a menu, such as `g`, `m` or `Space`, shows what
can follow, so you need not learn these tables by heart: press the first key
and read.

On macOS a terminal sends Alt only when its Option key is set to act as Meta:

- Terminal: Settings, Profiles, Keyboard, "Use Option as Meta key";
- iTerm2: Settings, Profiles, Keys, Left (or Right) Option key, "Esc+";
- Ghostty: `macos-option-as-alt = true` (or `left`, `right`);
- kitty: `macos_option_as_alt yes` (or `left`, `right`);
- WezTerm: `config.send_composed_key_when_left_alt_is_pressed = false`, and
  the same for `right_alt` (the left Option key sends Alt by default, the
  right one does not);
- Alacritty: `option_as_alt = "Both"` (or `"OnlyLeft"`, `"OnlyRight"`) under
  `[window]`.

Without it, Option and a letter type a symbol: `A-p` in a picker writes `π`
into the query instead of doing what `A-p` does. In Normal mode, the first
time such a symbol arrives where the key it came from has an `A-` binding,
yumete says so on the status line and names the setting for the terminal it
recognises; it says this once, and never again on that machine.

The editor's own messages write the space bar as `␣`, so `␣t o` is Space,
`t`, `o`.
