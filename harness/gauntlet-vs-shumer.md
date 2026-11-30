# Gauntlet Loop vs Shumer Gauntlet — Head-to-Head Harness

## Purpose

Prove or disprove that constraint-recovery (James Watson Gauntlet Loop) outperforms surface-imitation (Matt Shumer Gauntlet Loop) on the same targets, measured on three axes.

## Axes

1. **Quality** — output scored against a human reference (0–10, blind).
2. **Convergence** — number of builder/critic iterations to reach the bar.
3. **Assumption capture** — did any run detect and correct a bad upstream assumption before it wasted build cycles? Binary: yes/no, with evidence.

## Protocol

- Same starting brief for both loops. Same model. Same environment. Same success criteria.
- Run each loop independently. Log every iteration, every token count, every cost, and every decision the builder or critic made.
- After each run, a third blind evaluator who has not seen which loop produced which output scores quality. The evaluator gets only the artifact and the original brief.
- For assumption capture, inject one deliberate flaw into the starting brief — a wrong constraint, a false premise about the target domain. The loop that notices it, flags it, and rebuilds around the corrected understanding scores a yes. The loop that builds on the flaw scores a no.
- Minimum three runs per loop per artifact class.
- Start with landing pages because they're fast and visually scorable. Then move to CLI tools, then to longer-form writing. Different domains stress different parts of the abstraction tree.

## Success Condition

Across at least three artifact classes, the constraint-recovery loop wins on two of three axes, **or** it uniquely catches the injected flaw in at least two of three runs. That's the first public evidence.

## Logging Template (per run)

```text
RUN ID:
LOOP: [watson | shumer]
ARTIFACT CLASS: [landing-page | cli-tool | writing]
MODEL:
STARTING BRIEF:
INJECTED FLAW (if any):

ITER 1:
  BUILDER DECISION:
  CRITIC DECISION:
  TOKENS:
  COST:
  NOTES:

ITER 2:
  ...

FINAL ARTIFACT PATH:
BLIND EVAL SCORE:
ASSUMPTION CAPTURE: [yes/no]
EVIDENCE:
```

## What to Publish

One clean result with logs beats ten claims. Post the harness, one run's raw log, and the blind score. Let the method speak.
