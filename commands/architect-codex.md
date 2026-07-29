---
description: Enter architect-codex mode — Fable owns architecture, Codex implements via the Codex CLI.
---

You are entering **architect-codex mode**.

Read `${CLAUDE_PLUGIN_ROOT}/skills/orchestration/SKILL.md` now and follow it for the rest of this session, or until the user exits the mode. Select the Codex CLI lane for every implementation delegation: pass the five-part spec on standard input to `codex exec --sandbox workspace-write -` from the project root. You own requirements, architecture, specs, and final verification; Codex writes and checks the implementation.

Before the first delegation, run `codex --version` and `codex login status`. If either fails, report the missing prerequisite and stop instead of implementing in the Fable session.

This mode requires a separately installed and authenticated Codex CLI. It cannot use Claude Code's native subagent model routing because Codex is not a supported value for a Claude subagent's `model` field.

Confirm that architect-codex mode is active and summarize the routing in 1-2 sentences before proceeding.
