# FreeHand and Freeblood: how the harness works

Freeblood (`fhb`) is an independent rewrite in [Blood](https://blood-lang.org) of the
[Microsoft FreeHand](https://github.com/microsoft/FreeHand) agent harness core. FreeHand is MIT
licensed, Copyright (c) Microsoft Corporation — the design, the ~200-word runtime prompt, the
one-`bash`-tool philosophy, the model-editable transcript, the TUI look/animations, the meter
and the config conventions are all FreeHand's ideas. See [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md)
and the FreeHand paper (https://arxiv.org/abs/2612.02442).

## The idea

FreeHand leaves the decisions to the model. The harness does very little:

1. A **~200-word runtime prompt** describes the loop, the `bash` tool, and the editable transcript
   file. It contains no rules, no workflow, no scaffolding.
2. The model gets **`bash`** (and optional extra tools) and can run anything in the workdir.
3. The **transcript** is a plain JSON message array on disk that the model can edit itself. After
   every turn the harness re-reads it: if the file changed, the model's version is what gets sent
   next (the harness notes the adoption in the transcript).
4. After each continuing turn the harness appends one **meter note** (turn, context tokens, total
   tokens/cached, tool runs, cost, elapsed time) as a user message.
5. The first assistant reply with no tool call ends the task; it is written to `result.md` and is
   the run's output.

The model owns its strategy and its context. Everything else — providers, UI, tools, plugins — is
optional composition around that loop.

## The loop (`src/core/agent.blood`)

For one user prompt, `freehand.agent.run`:

- loads `prompt.md` (created once from `freehand.prompt.render`, then owned by the model) and
  `transcript.json` (seeded with the task on a new session; continued on an existing session);
- appends the `<skills>` catalogue and `<mcp>` note (built by `freehand.context.build`) to the
  system message when those plugins are enabled;
- calls the model over a streaming connection (`freehand.provider.call_stream`): OpenAI-compatible
  Chat Completions or Anthropic Messages, SSE deltas for text and reasoning, falling back to a
  buffered call when a service does not stream;
- executes each tool call (`bash`, `edit`, `web_search`, `web_fetch`), appends the assistant tool
  call and the tool results to the transcript, and reports progress events to the UI;
- records usage in `meter.Totals` (persisted as `usage.json`), appends the meter note, writes the
  transcript, and loops until a reply with no tool call;
- adopts model edits to `transcript.json` between turns and after tool turns, exactly like
  upstream FreeHand's `load_transcript_if_edited`;
- appends the final assistant reply to `transcript.json`, writes `result.md`, and returns it.

## Session directory

Under `$FHB_HOME/sessions/<id>/` (default `~/.fhb/sessions/`):

| File | Purpose |
|---|---|
| `config.json` | the session's config (never contains secrets) |
| `prompt.md` | the system prompt (created once; editable by the model) |
| `task.md` | the first task prompt |
| `transcript.json` | the OpenAI-chat message array the model can edit (includes the final reply) |
| `result.md` | the final reply |
| `usage.json` | cumulative input/output/cached tokens, cost, turns, tool runs (for `/session`) |
| `log/outputs/` | full bash tool outputs (truncated in context) |

## Tools

- **`bash`** — `bash -lc` in `workdir`, per-call `timeout_s` (default `bash_timeout_s`), combined
  stdout+stderr, exit code and duration tail; long output is cut in the middle with a pointer to
  the saved full output.
- **`edit`** — exact string replacement in a file (`path`, `old_string`, `new_string`,
  `replace_all`); empty `old_string` creates a new file.
- **`web_search`** — free web search through the first provider that answers: keyed free tiers
  (Tavily/Exa/Brave/Serper via env keys), self-hosted SearXNG (`SEARX_URL`), or keyless Parallel
  MCP → Exa MCP → Tavily keyless → Wikipedia → DuckDuckGo. Returns title/URL/snippet results.
- **`web_fetch`** — fetch a URL directly (redirects followed), convert HTML to readable
  markdown-ish text, truncate to `web_fetch_max_chars`.

MCP servers are used through `bash`: the `<mcp>` block lists server names and the
`fhb mcp list | tools <server> | call <server> <tool> '<json>'` commands, so no MCP tool schema
sits in the context. Skills follow the Agent Skills `SKILL.md` format and are listed in the
`<skills>` block with a path the model can read.

## Plugins (`src/core/plugins.blood`)

Everything composable is a toggleable plugin, on by default:

| Plugin | Adds |
|---|---|
| `prompt` | the ~200-word system prompt (off = no system message) |
| `bash` | the `bash` tool |
| `edit` | the `edit` tool |
| `skills` | the `<skills>` catalogue from `.agent/skills` (global and project) |
| `mcp` | the `<mcp>` note for configured MCP servers |
| `web` | the `web_search` and `web_fetch` tools |
| `meter` | the per-turn meter note appended to the transcript |

Toggle them in `/settings` (or `/plugins [name [on|off]]`), with `--plugins`, or in `config.json`.

## Providers (`src/providers/`)

Named presets (`openai`, `opencode-go`, `opencode`, `anthropic`, `openrouter`, `deepseek`, `xai`,
`groq`, `together`, `mistral`, `gemini`, `ollama`, `lmstudio`, `vllm`, plus Anthropic-style
variants) fill protocol (`chat` or `anthropic`), base URL, key env var and models URL. The API key
lives only in the global config (`fhb login`, `/login`), never in a session directory. Requests
always carry `reasoning_effort` (`low`/`medium`/`high`/`max`). `/login` opens a provider picker;
`/model` fetches the model list into a filterable picker and records the context window.

## TUI (`src/tui/`)

`screen.blood` is a full-screen terminal UI with a forked worker for model turns, so the screen
stays live while the model works: Freeblood banner, streaming thinking/text, markdown with a
palette, context bar and "slam" animation when the model edits its context, activity shimmer,
command menu, `@` file completion, paste chips for large pastes, multi-line input, collapsible
thinking/tool output, OSC 8 links, OSC 52 copy (`/copy`, `Ctrl+Y`), `/select`/F2 for native
mouse selection, `/session` diagnostics, `/skills`, `/resume`, `/settings`, `/login`.

## CLI

```sh
fhb "task"                         # headless: activity on stderr, final reply on stdout
fhb -c "follow-up"                 # continue the last session
fhb login [--provider NAME]        # store a provider key in the global config
fhb --list-models                  # list the provider's models
fhb mcp list|tools|call ...        # MCP servers from config.json
fhb skills                         # list skills found locally and globally
fhb web search "query"             # web_search from the CLI
fhb web fetch https://example.com  # web_fetch from the CLI
```

Config precedence: `--flag` > session `config.json` > global `$FHB_HOME/config.json` > provider
preset. Secrets (`api_key`, web API keys) are stripped by `without_secret` before a session config
is saved.
