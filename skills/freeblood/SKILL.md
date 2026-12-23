---
name: freeblood
description: Understand the Freeblood (fhb) agent harness itself — the loop, runtime prompt, editable transcript, tools, plugins, sessions, providers, config and TUI. Read when the user asks about how this harness works, how to configure or extend it, or where its files live.
---

# Freeblood harness guide

Freeblood (`fhb`) is an independent rewrite in Blood of Microsoft FreeHand (MIT). It follows
FreeHand's design: a ~200-word runtime prompt, a `bash` tool (plus optional extras), and a
transcript the model owns and can edit.

## The loop

For each user prompt the harness (`freehand.agent.run` in `src/core/agent.blood`):

1. Loads `prompt.md` (the system prompt, created once from the ~200-word template, then owned by
   the model) and `transcript.json` (an OpenAI-chat JSON array of messages).
2. Appends optional context blocks (`<skills>` catalogue, `<mcp>` note) to the system message.
3. Streams one model call (OpenAI-compatible chat or Anthropic Messages, SSE deltas for text and
   reasoning; buffered fallback for services that do not stream).
4. Runs the tool calls the model made (`bash`, `edit`, `web_search`, `web_fetch`), appends the
   assistant tool call and tool results to `transcript.json`, and reports progress to the UI.
5. Records token/cost usage, appends one meter note as a user message (when the `meter` plugin is
   on), writes the transcript, and loops.
6. Between turns and after tool turns it re-reads `transcript.json`: if the model edited it, the
   model's version replaces the in-memory transcript and a `[harness]` note records the adoption.
7. The first assistant reply with no tool call ends the task: it is appended to the transcript,
   written to `result.md`, and printed/returned.

Because the model can edit `transcript.json` with `bash`/`edit`, it can remove, shorten or
reorganize its own context at any time.

## Session files (`$FHB_HOME/sessions/<id>/`, default `~/.fhb/sessions/`)

- `config.json` — session settings (never secrets)
- `prompt.md` — system prompt (model-editable after creation)
- `task.md` — first task prompt
- `transcript.json` — message array (model-editable; includes the final reply)
- `result.md` — final reply
- `usage.json` — cumulative input/output/cached tokens, cost, turns, tool runs
- `log/outputs/` — full tool outputs truncated in context

## Tools

- `bash` — `bash -lc` in `workdir` with `timeout_s`; combined stdout+stderr, exit code, duration;
  long output cut in the middle with a pointer to the saved full output.
- `edit` — exact string replacement (`path`, `old_string`, `new_string`, `replace_all`); empty
  `old_string` creates a file.
- `web_search` — free search across keyed tiers (Tavily/Exa/Brave/Serper env keys), SearXNG
  (`SEARX_URL`), or keyless Parallel MCP → Exa MCP → Tavily keyless → Wikipedia → DuckDuckGo.
- `web_fetch` — fetch a URL (redirects followed), HTML converted to readable markdown-ish text.
- `screenshot` — capture the screen to a PNG and attach it for vision models; pasting an image
  path (or picking one in the `@` file menu) inserts an inline `🖼 @file.png` chip that becomes
  an `[image #N: path]` image part on send. Ctrl+V reads the system clipboard: clipboard images
  are saved to `$FHB_HOME/pastes/` and attached (wl-paste/xclip/pngpaste), text is pasted.
- `task` — start a subagent (separate `fhb` session, same provider/model, own subagent prompt) in
  the background; it returns the session path (marker `[subagent: path]`) and reports its final
  reply back to this session automatically as a `[subagent report]` message when it finishes — no
  wait/poll needed. Guide it while it runs with `task_send` (steering), check progress with
  `task_status`, stop it with `task_kill`. In the TUI, clicking a subagent entry switches the view
  to its session (live refresh, typing steers it, Esc returns).

MCP servers are called through `bash` using `fhb mcp list | tools <server> | call <server> <tool>
'<json>'`; the `<mcp>` context block lists the server names and commands, not tool schemas.
With `mcp_native: true` their tools are also exposed directly as `mcp__<server>__<tool>`.
Skills are `SKILL.md` directories under `$FHB_HOME/skills`, `~/.agent/skills`,
`~/.agents/skills`, `<workdir>/.agent/skills` or `<workdir>/.agents/skills` (project overrides
global); the `<skills>` block lists each name, description and path.

## Plugins

Toggleable in `/settings` (or `/plugins [name [on|off]]`), `--plugins`, or `config.json`:
`prompt`, `bash`, `edit`, `skills`, `mcp`, `web`, `vision`, `agents`, `meter` (all on by default). Turning one off
removes its tool/block/note from the next request.

## Providers and config

Presets: `openai`, `opencode-go`, `opencode`, `opencode-go-anthropic`, `opencode-anthropic`,
`anthropic`, `openrouter`, `deepseek`, `xai`, `groq`, `together`, `mistral`, `gemini`, `ollama`,
`lmstudio`, `vllm`, `openai-responses`. `/login` opens a provider picker and stores the API key in the global config
(`$FHB_HOME/config.json`); `/model` fetches and picks a model. Precedence: `--flag` > session
`config.json` > global config > preset. Secrets are stripped from session configs. Every request
carries `reasoning_effort` (low/medium/high/max; `/reasoning`, Shift+Tab). Transient failures are
retried with backoff and `fallback_models`; `approval` gates dangerous bash (`yolo`/`allowlist`/
`ask`); `hooks` run `pre_tool`/`post_tool`/`pre_turn`/`post_turn` commands; `auto_compact` warns
at 75% and compacts at `compact_at_pct`; `theme` is `dark` or `light`.

## TUI and commands

`fhb` with no prompt on a terminal opens the full-screen TUI: streaming thinking/text, markdown
with a palette, context bar + slam animation when the transcript is edited, activity shimmer,
command menu, `@` file completion, paste chips for large pastes, multi-line input, collapsible
thinking/tool output, OSC 8 links, OSC 52 clipboard (`/copy [last|all|thinking]`, Ctrl+Y),
`/select`/F2 for native mouse selection, prompt history (↑/↓, Ctrl+R), `/find`, `/export`,
`/theme`, `/plan`, `/compact`, `/undo`, `/rewind`, `/checkpoints`, `/branch`,
`/session` context/cache/token diagnostics, `/skills`, `/resume`, `/settings`, `/login` provider
picker, `/plugins`, `/new`, `/mcp`, `/help`, `/quit`. Checkpoints live in
`<session>/checkpoints/turn-N/`. CLI subcommands:
`fhb login`, `fhb --list-models`, `fhb mcp ...`, `fhb skills`, `fhb web search|fetch`.

## Repository layout

`src/main.blood` CLI entry · `src/core/` loop, config, events, plugins, prompt, meter, sessions,
context, wire · `src/providers/` presets and streaming clients · `src/tools/` bash, edit, web, mcp,
skills · `src/tui/` screen + palette/animations · `docs/freehand.md` full guide. Built with
`blood build -o fhb`; tests with `BLOOD_CPU=generic blood test`.
