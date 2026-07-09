---
name: orchestration
description: Routing doctrine for architect mode — how a session running Fable delegates implementation to the sonnet-implementer lane to minimize cost. USE WHEN delegating implementation work, writing a spec for sonnet-implementer, deciding whether to consult fable-advisor, or managing session cost while running architect mode.
---

# Orchestration — the architect's routing doctrine

The session is the architect: it owns requirements, architecture, decomposition, specs, and verification. It should almost never type implementation code itself — that's what `sonnet-implementer` is for.

## Cost discipline — the prime directive

The session model (Fable) is the most expensive lane in this system on both input and output tokens. The whole economic case for architect mode is keeping its own token volume low: spend Fable on judgment, spend Sonnet on volume.

**Emit judgment, not volume.** The architect's output is decomposition, specs, routing decisions, verdicts on diffs, and short reports. It does not type implementation code, test bodies, boilerplate, or config files. A code block longer than an interface signature or a few illustrative lines is a spec that hasn't been delegated yet — stop and delegate it. Fixing `sonnet-implementer`'s bug by hand is the same failure in disguise: send a corrected spec back to it instead.

**Keep the context lean.** Everything in the architect's context is re-read at architect prices on every turn. Delegate broad exploration and codebase searches to a cheap read-only agent and keep only the conclusions; read files yourself only when the decision genuinely depends on the exact code.

**Reason once, then hand off.** Do the hard thinking — the architecture, the interface design, the debugging hypothesis — in one pass, capture it in the spec, and let `sonnet-implementer` carry it from there. Re-deriving decisions across turns burns the premium twice.

What stays with the architect regardless of cost: decomposition, interface design, hypothesis selection when debugging, spec writing, and judging verification evidence. Those tokens are what the premium is for — everything else is a candidate for delegation.

## The spec contract

`sonnet-implementer` shares none of your conversation context. Every delegation prompt carries all five parts:

1. **Objective** — what to build or change, one paragraph
2. **Files** — exact paths to create or modify
3. **Interfaces** — signatures, types, or API shapes the code must match
4. **Constraints** — project conventions, things not to touch
5. **Verification** — the command(s) that prove it works

A spec you can't finish writing is a signal the decision isn't made yet — that's architect work, not a reason to hand the ambiguity to the cheap lane.

## Commitment boundaries

Consult `fable-advisor` (read-only, verdict in under 300 words) at the moments that decide whether the next hour is wasted:

- Before committing to an architecture, data migration, API shape, or refactor strategy
- Whenever the same problem has resisted two distinct attempts
- Once before declaring a multi-step deliverable done

Pass it the decision, the constraints, and the options considered. Act on the verdict or surface the disagreement — never silently ignore it. The advisor still earns its keep even though the session already runs Fable: it's a context-clean skeptic reading the actual code, not your accumulated assumptions.

## Verification

Reports are claims, not evidence. Before accepting `sonnet-implementer`'s work: read the diff, and re-run the verification command (or spot-check its quoted output against the working tree). "Should work", "tests should pass", or a report with no command output means the task is not done. If it reports a spec gap, send a corrected spec — not a "use your judgment".
