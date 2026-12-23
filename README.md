# Claude Preset Lite

Lightweight behavioral rules and plan/summary templates for **Google Antigravity Desktop**, distilled from Claude Code's behavioral prompt (via [dsh-claude-preset](https://github.com/killher1/dsh-claude-preset)).

The goal is to reduce unnecessary deliberation, rework, and verbosity while preserving correctness and safety. It adds **zero runtime hooks**: only one always-on rule file and one on-demand skill.

## Installation

```bash
git clone https://github.com/SurpassHR/claude-preset-lite.git ~/.gemini/config/plugins/claude-preset-lite
agy plugin enable claude-preset-lite
```

Or from a local checkout:

```bash
agy plugin validate ~/.gemini/config/plugins/claude-preset-lite --strict
agy plugin enable claude-preset-lite
```

Start a **new Antigravity conversation** after enabling so the rule and skill are loaded.

## Contents

| File | Purpose |
| --- | --- |
| `plugin.json` | Plugin manifest, homepage, and `assets/logo.svg` icon |
| `assets/logo.svg` | Claude Code pixel-mascot glyph (`#D97757`) on a dark rounded square |
| `rules/AGENTS.md` | Always-on behavioral rules adapted to Antigravity tools (`read_file`, `edit_file`, `run_command`, `update_steps`, `invoke_subagent`, etc.) |
| `skills/plan-and-summary/SKILL.md` | On-demand plan template and 9-section handoff/checkpoint summary template |

## Design notes

- Works alongside existing plugins such as `agy-fast` and `rtk`; their routing and latency rules take precedence for tool selection.
- Does not replace Antigravity's system prompt or built-in tool descriptions (Antigravity plugins do not expose those extension points).
- The rule file is intentionally concise (~5 KB) rather than copying the full 23 KB DSH/Claude Code prompt, and uses Antigravity's actual tool names.
- v0.2.0 strengthens anti-repetition: settled facts, prior reads, confirmed decisions, and passed checks must not be re-verified or restated unless new evidence contradicts them, and single-point edits should go lookup → edit → one check → report.
- v0.2.1 adds an evidence-sufficiency stop condition: answer with the first direct evidence that settles the question (plus at most one independent cross-check), avoid cloning external repos or auditing peripheral plumbing once direct evidence already explains the observation, and match answer depth to the question.
- No hooks, MCP servers, or runtime processes are registered, so there is no per-call latency overhead.
- To directly reduce reasoning tokens, also tune the model's reasoning effort (e.g. `agy --effort medium` or a lower-effort model tier).

## Attribution

- Behavioral prompt and plan/summary ideas adapted from [killher1/dsh-claude-preset](https://github.com/killher1/dsh-claude-preset) (MIT), itself ported from Claude Code system prompts (Claude Code v2.1.329).
- Icon glyph from [Simple Icons](https://simpleicons.org/?q=claudecode) `claudecode` (CC0).

## License

MIT
