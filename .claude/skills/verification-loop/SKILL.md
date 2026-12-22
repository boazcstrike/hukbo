---
name: verification-loop
description: Post-implementation quality gate — build, type-check, lint, tests with coverage threshold, secret scan, and debug-statement sweep, run as an ordered loop. Use after completing a feature or significant code change, before opening a PR, after refactoring, or whenever confirmation is needed that quality gates pass. Triggers on "is this ready", "verify my changes", "check before I push", "run the quality gates".
---

# Verification Loop

The gate is a command, not a procedure to run by hand:

```bash
bo verify
```

It detects the stack, then runs build, type-check, lint, test, a secret scan,
and a debug-statement sweep in that order, printing one row per stage with a
real verdict. A stage that cannot run is reported as `skip` with the reason —
never dropped silently, because a silently short gate reads as a pass.

When a project ships its own canonical gate (`scripts/verify.ps1`), `bo verify`
delegates to it and reports that script's real exit code. The project's gate
stays authoritative.

```bash
bo verify --stage test
```

Runs one stage alone, which is what you want once the full gate has told you
which stage failed.

Exit codes: `0` every stage passed, `1` at least one failed, `2` the invocation
itself was wrong.

## Reporting the result

Paste what the command printed. A change is not verified because it compiled,
and a passing unit suite is not a manual smoke check. If a stage failed, say so
with its output. If a stage was skipped, say that too.

## What still needs a human

Coverage thresholds, diff review for unintended changes, and any interactive
behaviour are outside the gate. Read the diff yourself, and never mark a manual
smoke-test row as passing on the strength of a green gate.
