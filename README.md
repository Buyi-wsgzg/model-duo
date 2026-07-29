# model-duo

**Fable architecture with Sonnet 5, Opus 5, or Codex implementation.**

The three architect modes are peers. The prefix names Fable's role; the suffix names the implementation lane:

| Mode | Orchestrator | Implementation lane |
|---|---|---|
| **architect-sonnet** | Fable 5 | Sonnet 5 via `sonnet-implementer` |
| **architect-opus** | Fable 5 | Opus 5 via `opus-implementer` |
| **architect-codex** | Fable 5 | Codex via `codex exec` |

All three modes use the same five-part spec, commitment boundaries, and verification rules. `fable-advisor` remains the shared read-only reviewer.

Advisor-only mode is separate from those implementation choices: the current Claude session implements and consults `fable-advisor` only at commitment boundaries.

**A note on reliability:** the "consult at commitment boundaries" rule is a plain-language instruction, not an enforced gate. When a review must happen, use `/model-duo:review`.

## Install

```
claude plugin marketplace add https://github.com/Buyi-wsgzg/model-duo.git
claude plugin install model-duo@model-duo
```

## Use it

**Advisor-only** (current session implements, Fable reviews commitment boundaries):

```
/model-duo:advisor
Migrate our checkout sessions from Postgres to Redis — plan it,
consult your advisor before committing, then implement.
```

**architect-sonnet** (Fable owns architecture, Sonnet 5 implements):

```
/model fable
/model-duo:architect-sonnet
Add rate limiting to our public API. Design it, delegate the
implementation, and verify the evidence before you call it done.
```

**architect-opus** (Fable owns architecture, Opus 5 implements):

```
/model fable
/model-duo:architect-opus
Refactor the parser around a single explicit grammar and verify compatibility.
```

**architect-codex** (Fable owns architecture, Codex implements):

```
/model fable
/model-duo:architect-codex
Add the missing authorization checks and their regression tests.
```

architect-codex mode requires `codex` to be installed and authenticated. It invokes `codex exec --sandbox workspace-write -`; it is the only mode that uses an external CLI.

To make a doctrine always-on, add a line to your project's `CLAUDE.md`, e.g.:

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

**Can this change what `/model` shows me?** No — `/model` is a built-in Claude Code command with no plugin extension point. architect-sonnet and architect-opus use subagent model pinning; architect-codex uses `codex exec` because Codex is not a valid Claude Code subagent model.

**Does this work on claude.ai?** No — subagent model routing is Claude Code only (CLI, desktop, VS Code, web).

**What should the main session run?** The three architect modes are designed for a Fable 5 session. Run `/model fable` before selecting one.

## License

MIT
