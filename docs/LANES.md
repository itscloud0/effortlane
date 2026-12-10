# Lanes: profiles and routing for Claude Code, Codex and Hermes

`lane` picks which of three lanes a task needs, then starts your agent with that
lane's model and reasoning effort. It works with Claude Code, Codex and Hermes and needs
only the macOS system Python (3.9+). The lane comes from the **decider**: local rules,
or Jev if you add your own TypeSafe/Jev key (optional). Claude Code sessions run under a
[profile](#profiles): one named set of model, decider, subagents and cost guards that a
trial can compare against another.

| Lane | Claude Code | Codex | Hermes (openai-codex provider) |
|---|---|---|---|
| light | `haiku`, effort low | newest Luna, low | newest Luna |
| standard | `sonnet`, effort medium | newest Terra, medium | newest Terra |
| deep | `opus`, effort high | newest Sol, high | newest Sol |

Codex roles resolve against your local Codex catalog (`~/.codex/models_cache.json`),
so a new Sol release is picked up without editing anything. Hermes has no per-launch
effort flag, so only its model changes; with a non-Codex provider set its models in
`lane.json` (see below) or Hermes keeps its own default.

## Install

```sh
git clone https://github.com/itscloud0/effortlane.git && cd effortlane
python3 lane.py install        # `lane` launcher, `claude` shell function (--jev: also add a Jev key)
lane doctor
lane trial start               # optional: measure before you trust it
```

`install` copies the runtime to `~/.local/share/effortlane-lane/`, adds
`~/.local/bin/lane`, and puts a marked `claude` function in `~/.zshrc` (or
`~/.bashrc`) after backing it up. **Nothing under `~/.claude` changes**: each launch
passes the harness to Claude Code with its own `--settings` and `--agents` flags, so
Claude's auto-updates, your settings, hooks, status line and aliases keep working.
`claude-native` (or `command claude`) bypasses Effortlane; `lane uninstall` removes
the function, the launcher and the runtime.

A Jev key is optional. `lane install --jev` asks for one (hidden prompt); it is read
from `TYPESAFE_API_KEY`, else from the Effortlane key file
(`~/.config/jev-codex-router/typesafe-api-key`, owner-only). An existing Effortlane
install shares the same key. Every user supplies their own key; none ships with the repo.

`"decider"` in `lane.json` (or per profile) says who picks the lane:

| decider | picks the lane with |
|---|---|
| `auto` (default) | Jev when a key is set, local rules otherwise |
| `rules` | local keyword rules only; nothing leaves the Mac |
| `jev` | Jev; without a key `lane` refuses and the hook only logs |

`install --global` instead writes the subagents and prompt hook into `~/.claude` for
every Claude session (IDE and Desktop included), with a settings backup.
`--model sonnet` also changes Claude's own default model.

## Seamless `claude`

Type `claude` as before. One line on stderr says what this session is:

| Profile | What runs | Set with |
|---|---|---|
| native (default) | your normal Claude; the decider records the lane it would pick | `"profile"` in `lane.json` |
| lanes | Opus main (your effort), `scout`/`builder`/`architect`, delegation hints, [cost guards](#cost-guards) | `claude --effortlane-auto` |
| any of yours | see [Profiles](#profiles) | `claude --effortlane-profile=NAME` |
| trial | random per new session: one of two profiles | `lane trial start [A B]` |
| off | plain Claude | `claude --effortlane-off`, `claude-native` |

`--continue`/`--resume <id>` keep the session's profile. `claude -p`, `--settings`,
`--agents` and subcommands (`claude mcp ...`, `claude update`) pass through untouched,
and so does anything run from scripts (shell functions only exist in interactive shells).
A `--model`/`--effort` you pass wins; such sessions are marked `manual` and left out of
the comparison. If planning a launch ever fails, native Claude starts.

## Where your tokens go: `lane xray`

```sh
lane xray            # last 7 days of Claude Code; --days N, --json
```

Reads Claude Code's own transcripts (usage numbers, timestamps, tool names and output
sizes only; nothing is stored or sent) and shows:

- the bill split into re-reading history (cache reads), cache writes, output and input,
  and main sessions vs subagents, priced per model;
- the typical request size, what is loaded before your first prompt (system prompt,
  tools, skills, MCP servers, CLAUDE.md), the largest tool outputs and image count, the
  CLAUDE.md and memory files loaded in each project (sizes only, paths never printed),
  and thinking (output tokens beyond the text and tool calls stored in the transcript);
- the levers ranked by what they would have saved on those same tokens: subagents on a
  cheaper model, cache reloads after breaks, the main session on a cheaper model, lower
  effort on routine turns, a smaller start-up load, images re-sent on later steps,
  CLAUDE.md size, and shorter sessions.

Repricing the same tokens is an upper bound: a cheaper model may take more steps. The
trial measures what actually happens.

## Cost guards

The lanes arm also turns on these guards:

- **Reload warning.** Every request re-sends the whole history; the prompt cache makes
  that cheap until it expires (1 h for Claude Code subscriptions, 5 min otherwise). The
  first prompt after it expired, in a session above 120k tokens, is blocked once with
  what it will cost (for Opus about 40 normal steps). Sending it again goes through;
  `/clear` with a short restatement is cheapest.
- **Cheaper subagents.** A subagent started without a model inherits the session's
  model. A `PreToolUse` hook gives a general-purpose subagent Sonnet and the read-only
  `Explore` agent Haiku (in one real week: general-purpose $854 on Opus vs $639 on
  Sonnet; Explore $49 on Sonnet vs $2 on Haiku). An explicit model, a named agent
  (`scout`, `architect`, your own) and forks are left alone.
- **Subagent lanes** (off by default, `"subagent_lane": true`). A subagent starts with
  fresh context, so choosing its model costs no cache. With this on, the profile's
  decider reads the general-purpose subagent's brief (sanitized like a prompt; Jev or
  local rules) and picks its lane: light Haiku, standard Sonnet, deep Opus, per
  `tiers.claude`. Without a Jev key under decider `jev`, or past the 3 s hook limit,
  the fixed `subagent_model` (or the inherited model) applies. Measure it against
  plain `lanes`: `"profiles": {"routed": {"guards": {"subagent_lane": true}}}`, then
  `lane trial start lanes routed`.
- **Earlier compaction.** Opus 5.5 and Sonnet 5.5 have a 1M window, so a session can
  grow to 400k+ before Claude Code compacts it, and every step re-reads all of it. The
  lanes arm launches with `--autocompact 300000`. Replaying a week of real transcripts,
  compacting at 300k instead of 400k cost about 9% less on main sessions (200k: about
  15%), after paying for the summaries and the rebuilt cache. 300k keeps most of a long
  task's detail; lower is not better, at 150k the extra compactions eat the gain. Your
  own `--autocompact` wins.

- **Context note.** The biggest lever on re-reading is starting unrelated work in a
  fresh session: `/clear` drops a 300k history to the ~40k start-up load. Above 100k the
  status line gets a second line, `effortlane: 280k re-sent every step · new task?
  /clear starts near 40k (~7x cheaper)`. It never interrupts. Guessing "new task" from
  the prompt was tried first and dropped: replayed on a week of real prompts, word
  overlap flagged ordinary follow-ups ("yes!", "I don't like the graphics") far more
  often than real topic changes, and pushes/merges were no better as a task boundary.

The session also gets short cost rules: searches across more than a few files, long logs
and test runs go to a subagent; independent tool calls go in one response; Grep, ranged
reads and filtered output instead of whole files and full logs.

Capping tool output was measured too and left out: re-reading old command output was
under 10% of main-session cost, and a 12k-character cap would have saved about 1%.

Tune or disable them in `lane.json`:
`"guards": {"reload_tokens": 200000, "subagent_model": "haiku", "explore_model": "sonnet", "compact_window": 200000}`,
or `"guards": false`.

## Profiles

A profile is everything Effortlane changes in a Claude Code session, under one name.
`lane profiles` lists them. Two are built in: `native` (changes nothing, only records)
and `lanes` (built from `lanes_arm`, `hints` and `guards`). Add your own in `lane.json`;
each extends another profile (`lanes` unless `extends` says otherwise) and overrides
only the fields it names:

```json
{
  "profiles": {
    "sonnet-lanes": {"model": "sonnet", "effort": "medium", "description": "Sonnet main, same helpers"},
    "guards-only": {"extends": "native", "guards": {"reload_tokens": 120000, "context_note_tokens": 100000}},
    "offline": {"decider": "rules"},
    "routed": {"guards": {"subagent_lane": true}}
  },
  "profile": "sonnet-lanes"
}
```

| Field | Meaning |
|---|---|
| `model`, `effort` | main session model and effort; `null` keeps Claude's own |
| `decider` | `auto`, `rules` or `jev` for this profile's prompt hook |
| `hints` | one-line delegation hint for light and deep prompts |
| `subagents` | pass the bundled `scout`/`builder`/`architect` |
| `cost_rules` | append the short cost prompt (delegate searches, batch tool calls) |
| `guards` | [cost guards](#cost-guards), merged into the parent's; `false` for none |
| `description` | shown at launch and in `lane profiles` |

`"profile"` sets what a plain `claude` runs outside a trial. Try one session with
`claude --effortlane-profile=NAME`; measure it with `lane trial start lanes NAME`.

## Trial and exact metrics

```sh
lane trial start --days 14     # each new interactive session: 50% native, 50% lanes
lane trial start lanes sonnet-lanes   # or any two profiles, baseline first
lane trial status              # sessions and prompts per arm so far
lane trial report              # the comparison; --json for raw numbers
lane trial stop
```

What the report measures, per arm:

- **API-equivalent cost**: every request in Claude Code's own transcripts
  (`~/.claude/projects/...`, subagent transcripts included), counted once per request ID
  and priced per model with input, output, cache-read and 5-minute/1-hour cache-write rates.
  The token counts are exact; the prices are API list prices, which rank the arms but are
  not your subscription bill. Only usage fields are read, never message text.
- **Account limit points**: the 5-hour and weekly `used_percentage` Claude Code gives the
  status line, recorded through a pass-through wrapper that still renders your own status
  line. Increases are attributed to an arm only across solo stretches (two consecutive
  samples from the same session with no other session active in between), so parallel
  sessions don't contaminate it. This is the closest available measure of the allowance.
- **Rework rate**: share of prompts that read like a failed first attempt ("still
  broken", "не работает", "revert that"). Only a boolean is stored.
- **Lines changed**: from the status line, as a sanity check of work done.

The verdict compares cost per prompt with a 95% bootstrap interval over sessions and
waits for at least 20 sessions with prompts in each arm. "Saves" requires the whole
interval below zero and rework no more than 5 points worse. Decider calls are made in
both arms (the native profile records the decider's choice), so they cancel out of the
comparison. Older trials logged the baseline as `control`; it is read as `native`.

## Use

```sh
lane claude "why does the sync worker deadlock under load"   # Jev -> deep -> claude --model opus --effort high
lane codex "rename getUser to fetchUser"                     # Jev -> light -> codex -m gpt-6-luna ...
lane hermes "summarize this repo's architecture"
lane claude                                                  # no task: standard lane, no Jev call
lane claude --print "explain src/router.ts"                  # one-shot: claude -p / codex exec / hermes -Q -q
lane claude --tier deep "..."                                # skip Jev
lane claude "..." -- --resume                                # after --: native args, unchanged
lane route "task text"                                       # show the lane without launching
lane stats --days 7                                          # lane mix, Jev vs fallback, Jev tokens
```

A native `--model`/`--effort` (or Codex `-m`, `-c model_reasoning_effort=...`) after
`--` always wins. Starting a prompt with `!light`, `!std` or `!deep`, or writing
`ultrathink`, forces a lane without asking Jev.

## Inside a Claude Code session

No Claude Code hook can change the running model or effort, so a session keeps the
model it started with. The lanes arm adds what can work inside a session:

- **Subagents** (`~/.claude/agents/`): `scout` (Haiku, low, read-only lookups),
  `builder` (Sonnet, medium, bounded edits) and `architect` (Opus, high, read-only
  diagnosis and plans). Their descriptions tell the main agent when to use each.
- **Main model**: Opus by default, at Claude's own effort, so the lanes arm is as strong
  as the control arm and the trial measures the guards and cheaper helpers. For an
  all-Sonnet arm (cheaper, riskier) set `"lanes_arm": {"model": null}` in `lane.json`;
  it then starts on the standard lane, Sonnet at medium effort.
- **Prompt hook** (`UserPromptSubmit`): asks the decider about each prompt (Jev: 2 s
  timeout, 3 s hard limit) and adds one line of context for light or deep prompts, pointing
  at `scout` or `architect`. Standard prompts add nothing. Disable hints with
  `"hints": false` in `lane.json`.

`/model` still switches any session by hand.

## What is sent, what is logged

- With decider `rules`, or `auto` without a key, nothing is sent anywhere.
- Sent to Jev: a sanitized excerpt from `core.sanitize_task` (absolute paths, URLs,
  emails, secrets, fenced code and code appendices are redacted), the agent name and
  the three lane descriptions.
- Never sent: prompts containing pasted content, prompts under 12 characters or mostly
  redacted. These use the local rules and are logged as `local`.
- If Jev times out or errors, local keyword rules pick the lane (`fallback`).
- Logged locally to `~/.local/state/effortlane-lane/routes.jsonl`: lane, source,
  reason names, model, effort, prompt length, a hashed session ID and Jev token counts.
  No prompt text.

## Configuration

`lane config --write` creates `~/.config/effortlane/lane.json` with the defaults:

```json
{
  "tiers": {
    "claude": {"deep": {"model": "opusplan", "effort": "high"}},
    "hermes": {"light": {"model": "anthropic/claude-haiku-5-5"}}
  },
  "rules": [{"pattern": "terraform|helm", "tier": "deep"}],
  "hints": true
}
```

Tiers you list replace the default for that agent and lane; `rules` are regexes checked
before Jev, first match wins.

## Limits

- The lane is chosen once, at launch. A session that turns out harder than its first
  prompt stays on its model until you `/model` it (Claude) or restart.
- Lane routing has no outcome evidence yet. Compare `/usage` (Claude) or the Codex
  status line before and after, and watch for rework: a cheap lane that needs a second
  attempt costs more than the right lane once.
