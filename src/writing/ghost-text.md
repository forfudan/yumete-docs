# Ghost text

When you stop typing in Insert mode, yumete can ask a language model how the
sentence goes on, and show its guess in grey after the cursor. The guess is
not in the file until you take it.

It is off until you turn it on, and it needs a model server you run yourself.

## The model

yumete talks to [llama.cpp](https://github.com/ggml-org/llama.cpp)'s
`llama-server`. Start it with a model file and a port:

```sh
llama-server -m Qwen3-1.7B-Base-Q4_K_M.gguf --port 8080
```

Use a **base** model, not a chat or instruct model: a base model goes on with
the text, while a chat model tends to answer it, explaining or commenting
instead of writing the next words. Qwen3-1.7B-Base or Qwen3-4B-Base as a
`Q4_K_M` GGUF file runs on an ordinary laptop; the larger one guesses better
and answers more slowly.

Nothing leaves your machine: yumete sends the text before the cursor, up to a
few paragraphs, to the address in `endpoint`, which is `127.0.0.1` unless you
point it elsewhere. Only plain `http://` is spoken.

## Taking a guess

| Key | What it does |
| --- | --- |
| `Tab` | writes the whole guess in |
| `→` (`↓` in vertical layout) | writes it in up to the next clause mark (`，` `；` `：` `、`, or the end of the sentence) and keeps the rest |
| the guess's next character | types it; the rest of the guess stays |
| any other key | puts the guess away, then does what it always does |

While no guess is shown, `Tab` and `→` do what they always do.

## When it asks

After a pause (half a second unless `pause` says otherwise), yumete asks
only when the cursor is at the end of what you are writing: at the end of the
line, or before nothing but closing marks such as `」` and spaces, with text
before it on the line. It does not ask:

- in front matter, code, tables or formulas;
- while a code is being composed in the input method;
- while the completion panel is open.

The guess and the completion panel are never on the screen together. A key
pressed while the model is still answering cancels the request, and its
answer is not shown.

If the server cannot be reached, yumete says so once in the status line and
then stays quiet until the server answers again or the settings change.

## Settings and commands

```toml
[ghost_text]
on = true
endpoint = "http://127.0.0.1:8080"
pause = 500
```

| Setting | Default | What it does |
| --- | --- | --- |
| `on` | `false` | whether a pause asks the model |
| `endpoint` | `"http://127.0.0.1:8080"` | where `llama-server` listens |
| `pause` | `500` | milliseconds without a key before it asks (100–5000) |

`:ghost-text` turns it on or off for the session; `:ghost-text on` and
`:ghost-text off` say which. While it is on, the right end of the command row
shows `ghost`.

To ask only when you want to, leave `on` false and bind `ghost_text_ask`,
which asks at once, without the pause:

```toml
[keys.insert]
"C-l" = "ghost_text_ask"
```
