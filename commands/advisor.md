---
description: Enter advisor-only mode — the current session implements and consults fable-advisor at commitment boundaries.
---

You are entering **advisor-only mode**.

For the rest of this session (or until the user exits the mode): implement work yourself as usual, but before committing to any architecture decision, data migration, or refactor touching 3 or more files — or whenever the same problem has resisted two distinct attempts — consult the `fable-advisor` agent. Pass it the decision, the constraints, and the options you've considered, and act on its verdict (or explicitly surface to the user if you disagree with it).

This mode is independent of the session's implementation model. The advisor remains useful even when the session already runs Fable because it reads the code with fresh context.

Confirm to the user that advisor-only mode is active and summarize the doctrine in 1-2 sentences before proceeding with their request.
