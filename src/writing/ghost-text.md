# Ghost text

When you stop typing in Insert mode, yumete can ask a language model how the
sentence goes on, and show its guess in grey after the cursor. The guess is
not in the file until you take it.

It is off until you turn it on, and it needs a model server you run yourself.

## The model

yumete talks to [llama.cpp](https://github.com/ggml-org/llama.cpp)'s
`llama-server` or to [Ollama](https://ollama.com). For `llama-server`,
start it with a model file and a port:

```sh
llama-server -m Qwen3-1.7B-Base-Q4_K_M.gguf --port 8080
```

Use a **base** model, not a chat or instruct model: a base model goes on with
the text, while a chat model tends to answer it, explaining or commenting
instead of writing the next words. Qwen3-1.7B-Base or Qwen3-4B-Base as a
`Q4_K_M` GGUF file runs on an ordinary laptop; the larger one guesses better
and answers more slowly.

For Ollama, fetch a base model, `<model>` below, and start the server, which
listens on port 11434:

```sh
ollama pull <model>
ollama serve
```

then tell yumete which server and which model:

```toml
[ghost_text]
server = "ollama"
endpoint = "http://127.0.0.1:11434"
model = "<model>"
```

Ollama needs the model's name, as `ollama list` shows it; with none, yumete
says so once and asks nothing.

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

If the server cannot be reached, or answers with an error, yumete says so
once in the status line and then stays quiet until the server answers again
or the settings change.

The last 32 answers are kept: back at text already asked about, by moving or
by undoing, the same guess comes at once without asking again.

## Filling in the middle

With `infill = true`, yumete also sends the text after the cursor: the rest
of the paragraph and the paragraphs after it, up to about 500 characters and
never past a heading. The model then writes what fits between the two. This
needs a model trained to fill in the middle, such as Qwen2.5-Coder; most
base models for prose are not, so it is off by default. `llama-server` is
asked at `/infill`, Ollama with a `suffix`.

## Settings and commands

```toml
[ghost_text]
on = true
server = "llama"
endpoint = "http://127.0.0.1:8080"
model = ""
pause = 500
infill = false
```

| Setting | Default | What it does |
| --- | --- | --- |
| `on` | `false` | whether a pause asks the model |
| `server` | `"llama"` | `"llama"` for `llama-server`, `"ollama"` for Ollama |
| `endpoint` | `"http://127.0.0.1:8080"` | where the server listens |
| `model` | `""` | the model's name in Ollama; `llama-server` ignores it |
| `pause` | `500` | milliseconds without a key before it asks (100–5000) |
| `infill` | `false` | also send the text after the cursor, for a fill-in-the-middle model |

`:ghost-text` turns it on or off for the session; `:ghost-text on` and
`:ghost-text off` say which. While it is on, the right end of the command row
shows `ghost`.

To ask only when you want to, leave `on` false and bind `ghost_text_ask`,
which asks at once, without the pause:

```toml
[keys.insert]
"C-l" = "ghost_text_ask"
```
