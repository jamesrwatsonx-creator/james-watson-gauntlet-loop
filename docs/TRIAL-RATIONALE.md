# Trial-First Rationale

## Decision

The ARCHITECTURE.md does **not** yet include an explicit adversarial premise-attack pass at intake. The bidirectional correction mechanism (Section 7) fires when a build defect traces back to an upstream assumption — but a false premise planted in the intake brief is not yet a build defect. It is a premise the Constraint State treats as given.

## Why we are not patching it before the first trial

1. **Prove the loop catches it natively.** The core thesis of this project is that the medium discloses itself during construction and bad assumptions fail on contact with what the thing actually is. If the false-premise axis passes without an added detection step, that is stronger evidence than any bolted-on check — it means the architecture already contains the answer.

2. **A patch before evidence is a cheat.** Adding an explicit "attack user premises" instruction would make the harness circular: we would be testing whether the loop follows an instruction we wrote, not whether the loop's construct surfaces the flaw on its own.

3. **If it misses, the diff is surgical.** One adversarial pass at intake, parallel with triage, not sequential. Hypotheses get attacked before recovery work begins. Delivery speed is unchanged because it is a single cheap pass. The commit will name the exact line.

## Protocol

- Run the harness in `harness/gauntlet-vs-shumer.md` as written.
- Log assumption-capture results per the template.
- If capture fails on two of three runs: patch ARCHITECTURE.md Section 2 (Organization A) or Section 13 (master loop) with the premise-classification pass, then re-run.
- If capture passes: publish the result. The loop beat the injected flaw without help.

## Status

Pending first trial run.
