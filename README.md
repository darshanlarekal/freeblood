# Freeblood (`fhb`) — FreeHand rewritten in Blood

A complete rewrite of the [FreeHand](https://github.com/microsoft/FreeHand) agent harness core
(`freehand -p` headless runtime) in [Blood](https://blood-lang.org). Same design: a ~200-word
runtime prompt, **one `bash` tool**, a context the model edits itself, and a meter line after
every turn. No GC, one native binary, typed effects.

> **Credits & inspiration:** Freeblood is an independent Blood rewrite *inspired by and ported
> from* **[Microsoft FreeHand](https://github.com/microsoft/FreeHand)** (MIT License, Copyright
> (c) Microsoft Corporation). The agent-harness design, the ~200-word runtime prompt, the
> one-`bash`-tool philosophy, model-managed transcript, the TUI look and animations, the meter
> and the config conventions all come from FreeHand. Huge thanks to Microsoft and the FreeHand
> authors — see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

> Blood is early pre-alpha and its TLS is unaudited. Do not use this in production.

## Build and test

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
BLOOD_CPU=generic blood test      # workaround for the 0.0.19 dev-mode link bug (anomalyco/blood#82)
blood build -o fhb                # -> ./fhb (~2.4 MB)
```

## Repository layout

```text
src/main.blood        CLI entry: flags, login, mcp/skills/web commands, headless run
src/core/             agent loop, config, events, plugins, prompt, meter, sessions, context, wire types
src/providers/        provider presets and clients (OpenAI-compatible chat + Anthropic Messages, SSE)
src/tools/            bash, edit, web (web_search + web_fetch), mcp, skills
src/tui/              full-screen TUI (screen.blood) and palette/animations (fx.blood)
skills/freeblood/     built-in harness skill (also embedded and listed by the skills loader)
docs/                 freehand.md harness guide + free web search provider research
```

## Usage

Log in once — the provider and its key are stored in the global config, and no environment
variables or flags are needed after that:

```sh
./fhb login --provider opencode-go     # paste the key (hidden) and press Enter; or echo KEY | fhb login ...
                                       # login fetches the model list and picks a default (deepseek-v4.1-flash first)
./fhb "fix the failing test"           # that's it
./fhb login --model glm-5.4            # switch models any time; no key re-entry
```

```sh
./fhb login --provider anthropic --model claude-sonnet-5-5   # Anthropic Messages API
./fhb login --provider openai --model gpt-5.5                # OpenAI
# log out: delete the key from ~/.fhb/config.json (or the whole file)
```

One-off runs without login (an env var, or `--api-key`, still work):

```sh
OPENAI_API_KEY=... ./fhb --model gpt-5.5 "summarise this repo"
./fhb --provider opencode-go --api-key oc_sk_... -m kimi-k3 "hello"
./fhb --provider ollama --model qwen3:8b "list the TODOs"     # local, no key
./fhb --api-base http://127.0.0.1:4000/v1 --model my-model "hello"
echo "list the TODO comments" | ./fhb -m my-model --workdir ~/project
./fhb -c "now fix the first one"                              # continue the last session
./fhb --help
```

Activity (assistant text, meter line) goes to **stderr**; the final reply goes to **stdout**.
Exit codes: `0` done, `2` stopped with an error message.

### Interactive TUI (FreeHand's look and animations)

Run `fhb` with no prompt on a terminal and it opens the full-screen UI, ported from FreeHand's
`tui.py`/`style.py`/`meter.py`:

```text


  ● Thinking…  4s                               context ━━━━━━╌╌╌╌╌╌  34%   $0.0012
 │  $ pytest -q · 1s
 ──────────────────────────────────────────────────────────────────────────────
 › Ask anything · / commands · @ files
 ──────────────────────────────────────────────────────────────────────────────
   deepseek-v4.1-flash   ? for shortcuts
```

- **Banner (Freeblood):** a braille microscope slide with a blood drop and smear, crimson spectrum from the drop to the tail, name/version,
  slogan, `provider/model` and directory, in FreeHand's dark roles shifted to a blood accent
  (`#F43F5E` accent, `#55555C` rules, `#FF4D8D` shell `$`, `#5CC98B` ok, `#FF6B6B` err,
  `#F2B84B` warn).
- **Markdown replies:** assistant text renders **bold**, `inline code`, *italic*, [links](url),
  # headings, bullets, quotes and fenced code blocks in the palette's colours instead of raw
  markers: headings with a coloured bar (blood red / amber / green), gold numbered-list
  markers, accent bullets, blue code on a dark band, fenced code with a `│` bar and accent
  quote bars. Markdown tables render as thin ruled grids (OpenCode-style: blue bold header row,
  a rule between every row, per-column alignment from the `:---:` separator, cell wrapping when a
  table is wider than the transcript, inline styling inside cells).
- **Links:** markdown links and `↗ URL` web_fetch lines are OSC 8 hyperlinks (underlined);
  hover underlines them in supporting terminals (kitty/ghostty/wezterm/foot) and
  **Ctrl+Click** opens the URL in your browser.
- **Activity line** while the model works: a breathing dot (`●`, 2.6 s pulse), what it is doing
  with a band of light sweeping along the words (shimmer, ~9 letters/s), elapsed seconds, and the
  running command with its own clock (`│ $ cmd · 3s`).
- **Context bar + slam:** the footer shows `context` with a `━` bar and percent (the model's
  context window is read from the provider's model list). When the model edits its own transcript
  the bar moves up to a 4-row stage, a breathing `◇◈◆` shimmers "The model is editing its own
  context", the edge pulls back and slams to the new level with a light trail, round sparks fly
  and the stage shakes, then it settles ("◆ The model edited its own context · 48.2K → 9.6K
  tokens (-80%)") and slides back — FreeHand's 30 fps keyframe plan, drawn at 60 fps.
- **Input** between two rules with the placeholder `Ask anything · / commands · @ files` (or
  `Write to the model; it reads this before its next step` while busy), `›` accent prompt, block
  cursor; Left/Right/Home/End, Backspace/Delete, Ctrl-U, bracketed paste, UTF-8 aware. Long input
  wraps and grows the input box up to 5 lines. Large pastes (>240 chars or 3+ lines) become a
  compact chip row above the input (`▣ #1 · 1,234 chars`, blue on a dark band) instead of
  flooding the line; Enter sends the typed text plus the pasted blocks (shown compactly as
  `▣ #1 · …` in the transcript), Backspace on an empty input removes the last chip, and Ctrl-U/Esc
  clears chips too. A final reply is shown once (only interim text before a tool call is echoed
  early).
- **Command menu:** typing `/` pops matching commands with descriptions above the input;
  `❯` marks the selection, ↑/↓ and the mouse wheel move it, Tab completes, Enter runs, Esc
  clears.
- **`@` file completion:** typing `@` opens a menu of project files under `workdir` (bounded
  walk skipping build dirs, basename matches first); keep typing to filter, ↑/↓ / wheel move,
  Tab or Enter inserts `@path `.
- **`?` shortcut sheet:** press `?` on an empty input for the key list — aligned columns on a
  dark band with keys in accent bold, descriptions in grey and `│` separators; Esc closes.
- **Streaming replies:** model turns stream over SSE (OpenAI-compatible `stream: true` with
  `stream_options.include_usage`, and Anthropic Messages `stream: true`). Reply text appears
  token by token as it arrives, and reasoning deltas are shown live in an expanded
  `✻ Thinking… N chars` block while the model thinks; services that do not stream fall back to a
  buffered call transparently.
- **Thinking blocks:** once the reply starts the live thinking block collapses to one
  `✻ Thinking · N chars ▸ click to expand` line; click it to expand or collapse the reasoning
  text — expanding re-anchors the view on the block so the reasoning stays on screen
  (`show thinking blocks` off hides them entirely).
- **Tool output:** a tool result shows its summary (`↳ 8 results`) plus the first two lines; click
  the entry to expand the full output (or collapse it again).
- **History, find, export, theme:** starting `fhb -c` or `fhb --session <dir>` loads that
  session's transcript, usage totals and prompt history at startup (so continuing a session shows
  the conversation immediately, not a blank screen). ↑/↓ on an empty input recalls prompt history
  (persisted in `$FHB_HOME/history`), `Ctrl+R` searches it; `/find` jumps to transcript matches; `/export`
  writes Markdown/HTML/JSON; `/theme light` remaps the palette for light terminals.
- **Reliability & control:** transient model errors (408/409/429/5xx/network) retry with
  exponential backoff (`retries`, `retry_backoff_ms`) and fall back to `fallback_models`;
  `approval` gates dangerous bash commands (`yolo`, `allowlist`, or `ask` — the TUI shows a
  ⚠ approval modal, y/Enter allows, n/Esc denies); `hooks` run shell commands on `pre_tool`,
  `post_tool`, `pre_turn` and `post_turn`; `auto_compact` warns at 75% of the context window and
  summarizes at `compact_at_pct`.
- **Checkpoints:** each user turn snapshots the transcript/result into
  `<session>/checkpoints/turn-N/` and backs up files before `edit`; `/undo` restores the last
  turn (files + transcript), `/rewind N` goes back to turn N, `/branch` forks the session.
- **Vision:** pasting an image path (or picking an image from the `@` file menu) inserts an inline
  chip token like `🖼 @pasted-image-1.png` into the input; on send it becomes `[image #N: path]`
  and is sent as an image part (OpenAI chat, Responses and Anthropic). **Ctrl+V** (or an empty
  bracketed paste) reads the system clipboard directly: a clipboard image (`image/png`, `jpeg`,
  `webp`) is saved under `$FHB_HOME/pastes/` and attached as a chip (Wayland `wl-paste`, X11
  `xclip`/`xsel`, macOS `pngpaste`); clipboard text is pasted as usual. The `screenshot` tool
  captures the screen and attaches it the same way.
- **Subagents** (the `agents` plugin): the `task` tool starts a separate `fhb` session in the same
  workdir with the same provider/model and returns its session path immediately
  (`[subagent: path]`). It runs in the background; **when it finishes its final reply is delivered
  back to the main session automatically** as a `[subagent report]` message (the parent's loop
  picks it up before its next model call, or the TUI starts a turn for it when idle) — there is
  no wait/poll tool. The model can still guide it with `task_send` (inject a steering message
  before its next model call), check progress with `task_status` and stop it with `task_kill`.
  A subagent gets its own system prompt (the base prompt plus a subagent section: work
  autonomously, nobody will answer questions, finish with a concise report for the parent).
  In the TUI, **clicking a subagent entry switches the view to that subagent's session** — its
  transcript refreshes live while it runs, typing queues steering guidance (instead of starting a
  competing turn — this works even while the main turn is still running), and once it finishes
  you can keep prompting it directly; **Esc** (or `/back`) returns to the parent session **at the
  exact place you left it** (same scroll position, your prompt and the subagent entry in view),
  replaying anything the main turn produced while you were away.
  Subagent sessions live under `<session>/subagents/sub_<id>/` with their own transcript, usage
  and `log/run.log`; reports land in `<session>/reports/`.
- **Copying & selecting:** `Ctrl+Y` or `/copy` copies the last assistant reply to the clipboard
  (OSC 52 — works over SSH and inside tmux/screen), `/copy all` copies the whole conversation and
  `/copy thinking` the last reasoning block. Terminals normally capture mouse drags while mouse
  reporting is on; `/select` or **F2** toggles a select mode that turns mouse reporting off so you
  can drag-select and copy with the terminal's own shortcut (the footer shows a warning-coloured
  `select mode` hint); press F2 or `/select` again to restore wheel-scroll and click-to-expand.
- **`/skills` panel:** a scrollable overlay listing each skill with its name, path and wrapped
  description (↑↓ / PgUp PgDn / mouse wheel scroll, Esc closes). The mouse wheel also scrolls the
  transcript and moves the selection in the model picker, resume picker and settings panels.
- **`/session` panel:** `✦ session` overlay with the session path/provider/model, a context
  window bar (`used / window`), last-call cache-hit rate, cumulative `input · output · cached ·
  cache rate · cost` and turns/calls/tool runs, then a colour-coded estimated token breakdown
  (`chars / 4`) of the next request. ↑↓ / PgUp PgDn / wheel scroll, Esc closes.
- **`/resume` panel:** lists earlier sessions (newest first, excluding the open one) with id, age,
  model, message count and first prompt; type to filter, ↑↓ / wheel move, Enter resumes — the old
  transcript is loaded back into the screen and the next turn continues that session. `/resume ID`
  resumes directly.
- **Shift+Tab** cycles the reasoning level silently — the footer (`model · level`) changes, no
  flash message; bare modifier keys (Shift, Ctrl, …) are ignored and type nothing.
- **Footer:** model on the left, `? for shortcuts` or a flash message; context bar/percent and
  cost on the right. Flash messages (`settings saved`, `model set to …`, `resumed …`) fade after
  about four seconds and the footer returns to the model line. While busy a pen spinner
  (`◜◠◝◞◡◟`) appears for model-list fetches.
- **Quitting:** Esc once clears the input and arms quit; Esc again within 2 s exits (Ctrl-C and
  Ctrl-D on an empty line also exit). On quit the TUI prints a session card with the Freeblood
  block logo, `Continue  <binary> -c`, `<binary> --session <path>`, session id, model,
  context/cost and elapsed time/turns/tool runs (the binary path is the real executable, so the
  printed commands can be pasted straight into the shell). Mouse wheel, ↑/↓, PgUp/PgDn scroll the transcript.
- **Async:** model turns run in a forked worker; the screen stays live (spinner, animations,
  scrolling) and progress (assistant text, tool start/end, meter, context edits) arrives over a
  channel. Slash commands are handled on the UI thread.
- **Slash commands:** `/login [provider]` (provider picker with filter, then masked key modal,
  fetches models, picks a default and its context window), `/logout`, `/model` (filterable picker: type to filter, ↑/↓ move, Enter
  chooses and saves it for this session and new ones; `/model NAME` switches directly; `/models`
  is accepted as an alias), `/settings` (thinking on/off, reasoning effort, plugin toggles),
  `/skills` (list skills found locally and globally), `/mcp` (list MCP servers),
  `/resume [id]` (pick an old session to continue), `/session` (scrollable panel: provider/model,
  context-window usage bar, last-call cache hit, cumulative input/output/cached tokens and cost,
  plus an estimated breakdown of the next request by system prompt, skills catalogue, MCP note,
  tool schemas, user messages, assistant replies, tool calls, tool results and harness notes),
  `/copy [last|all|thinking]`, `/select` (mouse selection mode), `/plugins [name [on|off]]`
  (opens settings on the plugin rows, or toggles a plugin directly), `/compact` (summarize the
  transcript), `/undo`, `/rewind N`, `/checkpoints`, `/branch`
  (fork the session), `/find [text]`, `/export [md|html|json] [path]`, `/theme [dark|light]`,
  `/plan <task>` (plan only), `/back` (leave a subagent view), `/new`, `/help`, `/quit`.
- Anything not starting with `/` is sent to the model as the next message of the same session.
- `fhb "task"` or a piped prompt stays headless; only a terminal with no prompt opens the TUI.

### Settings (`/settings`)

The settings panel toggles, saving to the session and global config immediately:

| Setting | Values | Effect |
|---|---|---|
| `show thinking blocks` | on / off | display the model's thinking (reasoning) blocks in the transcript; display only — requests always ask for reasoning |
| `plugin: prompt` | on / off | the ~200-word FreeHand system prompt (off = no system message) |
| `plugin: bash` | on / off | the `bash` tool |
| `plugin: edit` | on / off | the `edit` tool (exact string replacement / file creation) |
| `plugin: skills` | on / off | the `<skills>` catalogue from `.agent/skills` in the context |
| `plugin: mcp` | on / off | the `<mcp>` note listing configured MCP servers |
| `plugin: web` | on / off | the `web_search` and `web_fetch` tools |
| `plugin: vision` | on / off | image paste/vision attachments and the `screenshot` tool |
| `plugin: agents` | on / off | the subagent tools (`task`, `task_send`, `task_status`, `task_kill`) and subagent reports |
| `plugin: meter` | on / off | the per-turn meter note appended to the transcript |

**Reasoning level** is not in settings: `/reasoning [low|medium|high|max]` sets it (no argument
cycles), **Shift+Tab** rotates it from the input, `--reasoning-effort LEVEL` sets it at startup, or
`"reasoning_effort"` in `config.json` (default `high`). The level is sent with every request as
`reasoning_effort`, and the footer shows `model · effort`. Thinking blocks come from the reply's
`reasoning_content`/`reasoning` (Chat Completions) or `thinking` blocks (Anthropic); hide them
with `/settings` or `--hide-thinking` (`"show_thinking": false`).

Same settings from the CLI: `--hide-thinking`, `--reasoning-effort low|medium|high|max`,
`--plugins "prompt,bash,meter"` (comma-separated enabled plugins), or in `config.json`
(`"show_thinking": false`, `"reasoning_effort": "low"`, `"plugins": ["prompt", "bash"]`).

### Plugins and the edit tool

Everything the harness composes is a toggleable plugin (`src/core/plugins.blood`): **prompt** (system
prompt), **bash** (the bash tool), **edit** (a second tool), **skills** (the skills catalogue),
**mcp** (the MCP servers note), **web** (the `web_search` and `web_fetch` tools), **vision**
(image attachments + `screenshot`), **agents** (the subagent tools and reports), **meter** (status
note). Disable any in `/settings`, `--plugins`, or `config.json`; the request then carries
only the enabled tools (and no system message if `prompt` is off; skills/MCP blocks are appended
to the system message when enabled). Old configs holding the 4-plugin default (pre-skills/mcp), the 6-plugin
default (pre-web) or the 7-plugin default (pre-vision/agents) are migrated to the current default.

The **edit** tool replaces an exact string in a file:
`{ "path": "src/x.blood", "old_string": "a", "new_string": "b", "replace_all": false }` — it
refuses a missing or ambiguous match (naming the occurrence count), accepts `replace_all`, and
with an empty `old_string` creates a new file containing `new_string`. Paths are relative to
`workdir` (or absolute). Tool calls show in the activity line as `✎ path`.

### Skills (`.agent/skills`, local and global)

Agent Skills in the `SKILL.md` format: each skill is a directory with a `SKILL.md` whose
frontmatter has `name` and `description` (optionally `disable-model-invocation: true` to keep it
out of the model's context).

| Scope | Directories |
|---|---|
| global | `$FHB_HOME/skills`, `~/.agent/skills`, `~/.agents/skills` |
| project (relative to `workdir`) | `<workdir>/.agent/skills`, `<workdir>/.agents/skills` |

Project skills override global ones of the same name. The model is told about them in a
`<skills>` block appended to its system message — name, description and the SKILL.md path — and
reads the file with `bash`/`edit` when the task matches. `fhb skills` (or `/skills` in the TUI)
lists what was found; `plugin: skills` off hides the block. A built-in `freeblood` skill (harness guide, materialized
under `$FHB_HOME/builtin-skills/freeblood/SKILL.md`) is always listed last unless you define your
own skill with that name; the full harness guide is also in [`docs/freehand.md`](docs/freehand.md).

### MCP servers

Add servers under `"mcp_servers"` in the global `config.json`:

```json
{
  "mcp_servers": {
    "files": { "command": "npx", "args": ["-y", "some-mcp-server"], "env": { "TOKEN": "${MY_TOKEN}" } },
    "docs":  { "url": "https://example.com/mcp", "headers": { "Authorization": "Bearer ${DOCS_TOKEN}" } }
  }
}
```

A server with `command` is spawned per call and spoken to over stdio (JSON-RPC lines); one with
`url` uses streamable HTTP (one POST per message, JSON or SSE reply). `${NAME}` in env/headers is
read from the environment. FreeHand's model-facing design is kept: no MCP tool schema sits in
the context; the model is told the server names and these commands in an `<mcp>` block and uses
them through bash:

```sh
fhb mcp list                                  # configured servers
fhb mcp tools <server>                        # that server's tools (name: description)
fhb mcp call <server> <tool> '<json args>'    # call a tool and print its text result
```

`plugin: mcp` off hides the `<mcp>` note (the CLI commands still work); `/mcp` in the TUI lists
the servers. With `"mcp_native": true` the configured servers' tools are also exposed directly as
`mcp__<server>__<tool>` definitions (schemas fetched at startup; calls go through `fhb mcp call`).

### Web search and fetch (`plugin: web`)

Two model-facing tools, enabled by default:

- **`web_search`** `{ "query": "...", "limit": 5 }` — searches through the first provider that
  answers. With no keys set it uses free keyless providers in order: **Parallel MCP**
  (`mcp.parallel.ai/mcp`), **Exa MCP** (`mcp.exa.ai/mcp`), **Tavily keyless**, **Wikipedia**,
  then **DuckDuckGo HTML**. Setting any of `TAVILY_API_KEY`, `EXA_API_KEY`, `BRAVE_API_KEY`,
  `SERPER_API_KEY` puts that provider first (all have free tiers; see
  [`docs/free-web-search.md`](docs/free-web-search.md)), and `SEARX_URL=http://localhost:8888`
  uses a self-hosted SearXNG (with `format: json` enabled). Results come back as numbered
  title / URL / snippet entries.
- **`web_fetch`** `{ "url": "https://..." }` — fetches the URL directly (following up to 5
  redirects), converts HTML to readable markdown-ish text (drops scripts/styles/head, keeps
  headings, lists, links, paragraphs, `<pre>`, decodes entities) and truncates to
  `web_fetch_max_chars` (default 20000). Plain text and JSON are returned as-is.

From the CLI:

```sh
fhb web search "blood programming language"
fhb web fetch https://example.com
```

Config knobs: `web_provider` (`auto` or a provider name: `tavily`, `exa`, `brave`, `serper`,
`searxng`, `parallel`, `exa-mcp`, `tavily-keyless`, `wikipedia`, `duckduckgo`), `searx_url`,
`web_max_results` (default 5, capped at 10), `web_fetch_max_chars` (default 20000). Other
harness knobs: `theme`, `retries`, `retry_backoff_ms`, `fallback_models`, `approval`,
`allow_commands`, `hooks`, `auto_compact`, `compact_at_pct`, `mcp_native`, `prompt_cache`. The web API
keys are read from the environment on the main/UI thread and never written to a session config
(`without_secret` strips them along with the model key).

### Config precedence

`--flag` > the session's `config.json` > the global config (`$FHB_HOME/config.json`, default
`~/.fhb/config.json`, written by `fhb login`) > the provider preset. The API key is kept **only**
in the global config — a session's `config.json` never contains it, so the model, which can read
and edit its session directory through bash, never sees the key.

### Providers (`--provider`)

| Preset | Protocol | Base URL | Key env |
|---|---|---|---|
| `openai` / `openai-chat` (default) | chat | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| `openai-responses` | responses | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| `opencode-go` | chat | `https://opencode.ai/inference/go/openai/v1` | `OPENCODE_API_KEY` |
| `opencode` | chat | `https://opencode.ai/inference/openai/v1` | `OPENCODE_API_KEY` |
| `opencode-go-anthropic` | anthropic | `https://opencode.ai/inference/go/anthropic/v1` | `OPENCODE_API_KEY` |
| `opencode-anthropic` | anthropic | `https://opencode.ai/inference/anthropic/v1` | `OPENCODE_API_KEY` |
| `anthropic` | anthropic | `https://api.anthropic.com/v1` | `ANTHROPIC_API_KEY` |
| `openrouter` | chat | `https://openrouter.ai/api/v1` | `OPENROUTER_API_KEY` |
| `deepseek` | chat | `https://api.deepseek.com/v1` | `DEEPSEEK_API_KEY` |
| `xai` | chat | `https://api.x.ai/v1` | `XAI_API_KEY` |
| `groq` | chat | `https://api.groq.com/openai/v1` | `GROQ_API_KEY` |
| `together` | chat | `https://api.together.xyz/v1` | `TOGETHER_API_KEY` |
| `mistral` | chat | `https://api.mistral.ai/v1` | `MISTRAL_API_KEY` |
| `gemini` | chat | `https://generativelanguage.googleapis.com/v1beta/openai` | `GEMINI_API_KEY` |
| `ollama` | chat | `http://127.0.0.1:11434/v1` | none |
| `lmstudio` | chat | `http://127.0.0.1:1234/v1` | none |
| `vllm` | chat | `http://127.0.0.1:8000/v1` | none |

- **Three wire protocols:** `chat` (OpenAI-compatible Chat Completions), `anthropic` (Anthropic
  Messages, with prompt-cache breakpoints) and `responses` (OpenAI Responses API, SSE
  streaming). `--api-style chat|anthropic` overrides the preset; `--api-base`, `--api-key-env`,
  `--auth auto|bearer|x-api-key`, `--header "Name: Value"` (repeatable), `--max-tokens` override
  individual fields.
- **OpenCode Go / Console:** every paid and Go text model is served through both API families, so
  `opencode-go` (chat) covers GPT, Claude and the open models via Console translation. The harness
  sends a stable `x-opencode-session: ses_...` per conversation (persisted in `config.json`, reused
  on `-c`) and a `User-Agent: fhb/0.1.0`. Note: Blood's `pkg/http` always emits its own
  `User-Agent: blood` line, so the request carries both.
- **Anthropic-style requests** are converted from the internal OpenAI-chat transcript: system prompt
  at top level, tool calls as `tool_use` blocks, tool results as `tool_result` blocks, adjacent
  same-role messages merged (tool results + meter note share one user turn), `max_tokens` required.
- **Cost meter:** if the provider reports `usage.cost` (OpenCode Console does), it is used directly;
  otherwise set `cost_in_per_mtok` / `cost_out_per_mtok` in `config.json`.
- **`--list-models`** prints the provider's model ids (`GET .../models`; OpenCode presets use
  `/inference/go/v1/models` or `/inference/v1/models`).
- Local `http://` bases automatically enable cleartext + private-IP access in the HTTP client.

Flags: `-m/--model`, `--provider`, `--api-style`, `--api-base`, `--api-key-env`, `--auth`,
`--header`, `--max-tokens`, `--workdir`, `--session DIR`, `-c` (continue), `--max-turns`,
`--bash-timeout-s`, `--tool-output-max-chars`, `--list-models`.

Config lives in `$session/config.json` (written on every run); unknown keys in an existing file
are ignored.

## Session layout

```
~/.fhb/sessions/s<ns>/          (or --session DIR; FHB_HOME overrides ~/.fhb)
  prompt.md          system prompt, byte-identical to FreeHand's (transcript path filled in)
  config.json        settings this run used (provider, api_base, session_id, ...)
  task.md            the first user message
  transcript.json    the OpenAI-chat message array the model can edit (includes the final reply)
  result.md          the final reply
  usage.json         cumulative token/cache/cost totals (for /session; survives resume)
  log/outputs/       full bash output per tool call (t<turn>_c<call>.txt)
~/.fhb/last-session  path of the most recent session (-c reads it)
```

## How it mirrors FreeHand

- **Model-managed context.** `transcript.json` is rewritten after every turn. If the model edits
  it — between turns or mid-turn through `bash` — the harness adopts its version before the next
  call and appends the current turn's new items (assistant tool call + tool results) after it,
  then notes the adoption to the model, exactly like upstream's `load_transcript_if_edited`.
- **One tool.** `bash -lc`, model-set `timeout_s` (1..86400, default `bash_timeout_s`), combined
  stdout+stderr, exit code and duration tail; output over `tool_output_max_chars` is cut in the
  middle with a pointer to the saved full output.
- **Meter.** Tokens (incl. cached), bash calls, cost, elapsed seconds — appended as a user note in
  the transcript after each continuing turn and printed to stderr.
- **Stop condition.** First assistant reply with no tool call ends the run.

## Credits & inspiration

- **[Microsoft FreeHand](https://github.com/microsoft/FreeHand)** — the original agent harness
  this project is inspired by and ported from: the ~200-word runtime prompt, one `bash` tool,
  model-editable transcript, TUI design/animations, meter and config layout are FreeHand's ideas.
  FreeHand is MIT licensed, Copyright (c) Microsoft Corporation; see
  [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- **[Blood](https://blood-lang.org)** — the language and its `http`, `tls`, `terminal`, `tui`,
  `fuzzy`, `ansi` packages.
- Free web search providers and quotas are documented in
  [`docs/free-web-search.md`](docs/free-web-search.md).

## License

MIT — see [`LICENSE`](LICENSE). FreeHand's MIT notice is reproduced in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Not ported (yet)

Web/desktop UI, ACP, ChatGPT sign-in, OpenAI Responses API, automatic retries/backoff, images in
the transcript, compaction, hooks, transcript history for undo. Transcripts stay in the
OpenAI-chat shape even on the Anthropic protocol.
