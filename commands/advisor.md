---
description: Enter advisor-only mode — stay on Sonnet, consult the fable-advisor agent at commitment boundaries.
---

You are entering **advisor-only mode**.

For the rest of this session (or until the user exits the mode): implement work yourself as usual, but before committing to any architecture decision, data migration, or refactor touching 3 or more files — or whenever the same problem has resisted two distinct attempts — consult the `fable-advisor` agent. Pass it the decision, the constraints, and the options you've considered, and act on its verdict (or explicitly surface to the user if you disagree with it).

This mode is designed for a session running Sonnet, so most tokens are billed at the cheaper rate and the Fable-level judgment is reserved for the moments that matter. If you're not sure what model you're actually running as — there's no tool that can tell you — mention this to the user: if the session is actually already Fable, consulting `fable-advisor` is still worthwhile, just not for the cost-savings reason — it's a fresh, context-clean read of the code, free of this session's accumulated assumptions.

Confirm to the user that advisor-only mode is active and summarize the doctrine in 1-2 sentences before proceeding with their request.
