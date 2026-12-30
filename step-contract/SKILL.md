---
name: step-contract
description: Use when about to start an experiment, a batch of cluster/compute jobs, a paper edit, or other work whose "done" is fuzzy, or when judging whether such work is finished or good enough.
---

# Step Contract

## Core principle

**Before doing a non-trivial step, pin its contract. After the step, check against it. Never decide "done" by vibes or by asking someone to re-judge it.**

A step without acceptance criteria has no "done" — only an endless "is it good enough?" loop. Write the criteria *before* the work, when you have no sunk cost and no result to rationalize. Then completion is a checklist, not a feeling.

This exists to kill three failure patterns:
- Starting a run/experiment before anyone said what success looks like.
- Asking "are we done? / is it strong enough?" instead of checking the criteria you already have.
- Running ahead of the reason — doing a step you can't yet say *why* you're doing.

## The contract (write before doing the step)

```
WHAT:  <one line — what this step produces or changes>
WHY:   <one line — the question it answers or the reason it exists>
DONE WHEN:
  - <observable criterion 1>
  - <observable criterion 2>
  - <...>
WIN IF: <experiments only: baseline, metric, margin, guardrail>
```

**Rules for the fields:**

1. **WHAT and WHY are each one line.** If you can't state WHY in one line, you don't understand the step yet — stop and figure that out before running anything.
2. **Every DONE WHEN criterion is observable and binary.** Someone else (or you tomorrow) must be able to mark it true/false from evidence alone, without asking you.
   - ✅ `error decay slope < −0.5 on log-log`, `all 127 array jobs exit 0`, `make builds with 0 errors`, `PSNR on movers ≥ static − 1 dB`, `file results/tableau.csv exists with 6 rows`
   - ❌ `looks good`, `results are strong`, `renders are sharp enough`, `paper reads well`
3. **Where there's a "good enough" judgment, name the baseline, the metric, and the win condition.** "Strong enough for IEEE", "good enough to ship", "is it good enough?" are not criteria — they hide an absolute bar that doesn't exist. Replace with `beats <baseline/comparison row> on <metric>, no regression on <guardrail metric>; within-noise ties count as not cleared`. If a criterion needs a number you don't have yet (a runtime, a baseline score), make checking it an **action** (pull it from the source table / the queue / the logs) — never satisfy a criterion by asserting a figure from memory. For an experiment, put this in WIN IF, not DONE WHEN.
4. **Freeze criteria before you read the result — not necessarily before you act.** For a long or async step (a cluster batch, an overnight run), lock the criteria and kick the work off in the *same* move; do **not** block the run waiting for sign-off. State them as a **vetoable default** — "win = beats the baseline row on mean PSNR, no SSIM/LPIPS regression; say otherwise in the next few minutes or I run with this" — so work never stalls on silence. The thing you must never do is read the numbers first and *then* decide what counts as success. Changing a criterion after the fact is allowed only as an explicit, logged decision ("criterion 2 was wrong because X; new is Y") — never a silent slide.

## On completion — check, don't ask

When the step finishes, write the result **against each criterion**, pass or fail:

```
DONE WHEN:
  - all 127 array jobs exit 0        → PASS (sacct: 127/127 COMPLETED)
  - error decay slope < −0.5         → FAIL (got −0.31; see fig)
```

- All PASS → the step is done. Say so plainly. Do not ask "is it good enough?" — the criteria already answered that.
- Any DONE WHEN FAIL → the step is not done. The failing criterion dictates the next action.
- WIN IF not met → the step is done and the answer is no. Report the negative result; another attempt is a new step with its own contract.

If you're reaching for "are we done?", "is it strong enough?", or "what next?", you are missing a contract. Write one for the current step retroactively, then answer it yourself.

## Worked example (experiment batch)

Bad: submit the grid, wait, then ask "is now it strong enough for IEEE?"

With a contract, before submitting:

```
WHAT:  12-fit grid of the frozen-feature readout on the 6 Neu3D scenes, 2 seeds.
WHY:   decide if movers get sharper from feature-driven scale/opacity, or if the
       shared scaffold is the ceiling (open question from the 30 Nov readout).
DONE WHEN:
  - all 12 jobs exit 0 and write metrics.json
  - mover-PSNR reported per scene with mean ± std over 2 seeds
WIN IF: mean mover-PSNR beats the 30 Nov baseline by more than the seed std,
        with no SSIM/LPIPS regression; ties count as not cleared
```

Now "are we done?" is unaskable: either every DONE WHEN line is PASS (done, and WIN IF gives the verdict) or one is FAIL (do that, specifically).

## Rationalization table

| Thought | Reality |
|---|---|
| "The step is obvious, no need to write WHY" | If it's obvious, the one line costs nothing. If you can't write it, it wasn't obvious. |
| "I'll know success when I see it" | That's the loop this skill removes. Decide the bar before you can see the result and be tempted to move it. |
| "Let me just kick off the run, I'll define done later" | Criteria set after the result get fitted to the result. Set them first. |
| "The result is in — is it good enough?" (asked to a human/AI) | You already own the answer: check it against DONE WHEN. Only ask if no contract exists, then write one. |
| "Criterion 2 didn't pass but the result is basically fine" | Then criterion 2 was wrong. Change it *explicitly and logged*, don't quietly ignore it. |
| "Vague criteria are fine for exploratory work" | Exploratory steps still have an observable output ("produces a plot that shows X or not"). Make that the criterion. |
| "I'll hold the run until they confirm the criteria" | Don't block async work. State the criteria as a vetoable default and start in the same move; silence = run with the default. Freezing is about *judging*, not *acting*. |

## Red flags — you skipped the contract

- About to run/submit/build and you haven't stated DONE WHEN.
- Your DONE WHEN contains "good", "strong", "enough", "clean", "nice", "fine".
- You're asking another person or agent whether the work is done.
- You're starting a step you can't say the WHY of in one line.
- After a result, you changed what counts as success without saying so.

## Quick reference

1. Before a step: write **WHAT / WHY / DONE WHEN** (criteria observable + binary).
2. Can't write WHY in one line → don't start.
3. "Good enough" criteria name a **baseline + metric + win condition**; unknown numbers become actions, not guesses.
4. Long/async work: lock criteria as a **vetoable default** and start — don't block on sign-off. Freeze = before judging, not before acting.
5. After the step: mark each criterion **PASS/FAIL** from evidence. All PASS → done, state the verdict. Any DONE WHEN FAIL → do that, specifically. WIN IF not met → done, with a negative result.
6. Never outsource "is it done?" to a human or AI when a contract exists.
