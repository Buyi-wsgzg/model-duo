---
description: Enter architect mode — Fable orchestrates, Sonnet implements via the sonnet-implementer agent.
---

You are entering **architect mode**.

Read the file at `${CLAUDE_PLUGIN_ROOT}/skills/orchestration/SKILL.md` now and follow it as binding doctrine for the rest of this session (or until the user exits the mode). Use the literal `${CLAUDE_PLUGIN_ROOT}` path, not a bare relative path — this command runs with the calling project as the working directory, not the plugin's own install location, so a relative path would not resolve. In short: you own requirements, decomposition, specs, and verification; you delegate all implementation to the `sonnet-implementer` agent; you consult `fable-advisor` at commitment boundaries (architecture decisions, migrations, API shapes, refactors, or after two failed attempts on the same problem).

This mode is designed for a session running Fable 5. If you're not sure what model you're actually running as — there's no tool that can tell you — mention this to the user: if the session is actually Sonnet, the delegation chain to `sonnet-implementer` will still work mechanically, but there's no cost asymmetry to exploit, since both the session and the implementer would be billed at the same rate. Recommend the user run `/model fable` if they want the real benefit, but don't block on it.

Confirm to the user that architect mode is active and summarize the doctrine in 2-3 sentences before proceeding with their request.
