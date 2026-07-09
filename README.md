# model-duo

**Two lightweight Fable↔Sonnet dual-model patterns for Claude Code — no external CLIs, no extra subscriptions.**

Claude Code lets every subagent run on a different model than the session itself. `model-duo` packages two ways to use that:

| Mode | Session runs | Delegates to | Use when |
|---|---|---|---|
| **Advisor-only** | Sonnet 5 (cheap, does the work) | `fable-advisor` at commitment boundaries | You want Fable-level judgment only at the moments that matter, and cheap execution the rest of the time. |
| **Architect** | Fable 5 (expensive, judgment only) | `sonnet-implementer` for all typing | You want the smartest model making every call, but routed so most tokens land on the cheap lane. |

Both modes use the same `fable-advisor` agent — a read-only skeptic, consulted at commitment boundaries (architecture decisions, migrations, API designs, or a problem that's resisted two attempts). It never implements, only returns a verdict in under 300 words.

**A note on reliability:** the "consult at commitment boundaries" rule in both modes is a plain-language instruction, not an enforced gate — Claude Code has no mechanism to force a subagent call, so the session decides for itself whether a given moment qualifies. In practice it can miss the trigger, especially many turns into a conversation. When you need a review to definitely happen, use `/model-duo:review` (below) instead of relying on the ambient doctrine to notice.

## Install

```
claude plugin marketplace add <path-to-this-repo-or-future-github-repo>
claude plugin install model-duo
```

## Use it

**Advisor-only** (stay cheap, consult only when it counts):

```
/model-duo:advisor
Migrate our checkout sessions from Postgres to Redis — plan it,
consult your advisor before committing, then implement.
```

**Architect** (smartest model runs the show, cheap lane does the typing):

```
/model fable
/model-duo:architect
Add rate limiting to our public API. Design it, delegate the
implementation, and verify the evidence before you call it done.
```

To make either doctrine always-on, add a line to your project's `CLAUDE.md`, e.g.:

```
Before committing to any architecture decision, migration, or refactor
touching 3+ files, consult the fable-advisor agent and act on its verdict.
```

**Force a review** (guaranteed, no reliance on the session recognizing the moment):

```
/model-duo:review Should we migrate checkout sessions from Postgres to Redis,
given we need sub-5ms reads and can't tolerate stale data?
```

This works regardless of which mode you're in — it skips straight to invoking `fable-advisor`, no self-judgment involved.

## FAQ

**Can this change what `/model` shows me?** No — `/model` is a built-in Claude Code command with no plugin extension point. This plugin achieves the dual-model pattern through subagent model-pinning and a skill instead.

**Does this work on claude.ai?** No — subagent model routing is Claude Code only (CLI, desktop, VS Code, web).

**What if my session model doesn't match the mode I picked?** Both commands still function — see each command's own text for what you lose (cost savings) versus what you keep (the advisor's fresh-context value) when the model doesn't match the intended mode.

## License

MIT
